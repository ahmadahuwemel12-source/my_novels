from flask import Flask, render_template_string, request, redirect, url_for, session
from flask_sqlalchemy import SQLAlchemy
from datetime import datetime

app = Flask(__name__)
# مفتاح أمان لتفعيل ميزة الجلسات (Sessions) لحماية لوحة التحكم
app.secret_key = 'super_secret_key_world_of_novels'

# 🔒 كلمة المرور الخاصة بك لدخول لوحة التحكم (يمكنك تغييرها من هنا)
ADMIN_PASSWORD = "admin123" 

# إعدادات قاعدة البيانات المحلية
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///novels.db'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
db = SQLAlchemy(app)

# --- نماذج قاعدة البيانات (Database Models) ---

# جدول الروايات
class Novel(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    title = db.Column(db.String(200), nullable=False)
    author = db.Column(db.String(100), nullable=False)
    content = db.Column(db.Text, nullable=False)  # نص الرواية أو الفصل
    comments = db.relationship('Comment', backref='novel', lazy=True)

# جدول التعليقات والآراء
class Comment(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    user_name = db.Column(db.String(100), nullable=False)
    text = db.Column(db.Text, nullable=False)
    rating = db.Column(db.Integer, default=5) # تقييم من 5 نجوم
    date_posted = db.Column(db.DateTime, default=datetime.utcnow)
    novel_id = db.Column(db.Integer, db.ForeignKey('novel.id'), nullable=False)

# --- واجهات الموقع وتصميم الـ HTML ---

# الصفحة الرئيسية: تعرض الروايات وتظهر لوحة التحكم للمدير فقط
INDEX_TEMPLATE = """
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>عالم الروايات</title>
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background-color: #f4f1ea; color: #333; margin: 0; padding: 20px; }
        .container { max-width: 800px; margin: auto; background: white; padding: 20px; border-radius: 8px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
        h1 { color: #8b5a2b; text-align: center; }
        .novel-card { border-bottom: 1px solid #ddd; padding: 15px 0; }
        .novel-card a { text-decoration: none; color: #8b5a2b; font-size: 1.3rem; font-weight: bold; }
        .novel-card a:hover { color: #5c3a1a; }
        .add-form { background: #e9e4d9; padding: 15px; border-radius: 5px; margin-bottom: 20px; }
        input, textarea, button { width: 100%; padding: 10px; margin: 5px 0; box-sizing: border-box; border: 1px solid #ccc; border-radius: 4px; }
        button { background-color: #8b5a2b; color: white; border: none; cursor: pointer; font-size: 1rem; }
        button:hover { background-color: #5c3a1a; }
        .admin-btn { background-color: #333; color: white; padding: 6px 12px; text-decoration: none; float: left; border-radius: 4px; font-size: 0.9rem;}
    </style>
</head>
<body>
    <div class="container">
        {% if session.get('is_admin') %}
            <a href="/logout" class="admin-btn">تسجيل الخروج (أدمن)</a>
        {% else %}
            <a href="/login" class="admin-btn">دخول الإدارة 🔒</a>
        {% endif %}
        
        <h1>📚 مرحباً بك في عالم الروايات 📚</h1>
        
        {% if session.get('is_admin') %}
        <div class="add-form">
            <h3>✍️ لوحة التحكم: أضف رواية أو فصلاً جديداً</h3>
            <form action="/add_novel" method="POST">
                <input type="text" name="title" placeholder="عنوان الرواية / الفصل" required>
                <input type="text" name="author" placeholder="اسم الكاتب" required>
                <textarea name="content" rows="6" placeholder="اكتب نص الرواية هنا..." required></textarea>
                <button type="submit" style="background-color: #4CAF50;">نشر الفصل فوراً 🚀</button>
            </form>
        </div>
        {% endif %}

        <h2>📖 الروايات المتاحة للقراءة:</h2>
        {% for novel in novels %}
        <div class="novel-card">
            <a href="/novel/{{ novel.id }}">{{ novel.title }}</a>
            <p>بواسطة: <b>{{ novel.author }}</b></p>
        </div>
        {% endfor %}
    </div>
</body>
</html>
"""

# صفحة تسجيل دخول الإدارة
LOGIN_TEMPLATE = """
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>تسجيل دخول الإدارة</title>
    <style>
        body { font-family: sans-serif; background-color: #f4f1ea; display: flex; justify-content: center; align-items: center; height: 100vh; margin:0;}
        .login-box { background: white; padding: 30px; border-radius: 8px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); width: 300px; text-align: center;}
        input, button { width: 100%; padding: 10px; margin: 10px 0; box-sizing: border-box; }
        button { background-color: #8b5a2b; color: white; border: none; cursor: pointer; }
    </style>
</head>
<body>
    <div class="login-box">
        <h3>🔒 تسجيل دخول المدير</h3>
        {% if error %}<p style="color: red;">{{ error }}</p>{% endif %}
        <form method="POST">
            <input type="password" name="password" placeholder="أدخل كلمة المرور السرية" required>
            <button type="submit">دخول</button>
        </form>
        <a href="/" style="color: #8b5a2b; text-decoration: none; font-size: 0.9rem;">⬅️ العودة للموقع</a>
    </div>
</body>
</html>
"""

# صفحة قراءة الرواية والتعليقات للزوار
NOVEL_TEMPLATE = """
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>{{ novel.title }}</title>
    <style>
        body { font-family: 'Segoe UI', sans-serif; background-color: #f4f1ea; padding: 20px; }
        .container { max-width: 800px; margin: auto; background: white; padding: 30px; border-radius: 8px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
        .content { font-size: 1.2rem; line-height: 1.8; text-align: justify; white-space: pre-line; background: #faf8f5; padding: 20px; border-left: 4px solid #8b5a2b; margin-bottom: 30px; }
        .comment-box { background: #f9f9f9; padding: 10px 15px; margin: 10px 0; border-radius: 4px; border-right: 3px solid #ccc; }
        .rating { color: #ff9800; font-weight: bold; }
        input, textarea, select, button { width: 100%; padding: 10px; margin: 5px 0; box-sizing: border-box; }
        button { background-color: #8b5a2b; color: white; border: none; cursor: pointer; }
    </style>
</head>
<body>
    <div class="container">
        <a href="/" style="color: #8b5a2b; text-decoration: none;">⬅️ العودة للرئيسية</a>
        <h1>{{ novel.title }}</h1>
        <p>الكاتب: <b>{{ novel.author }}</b></p>
        <div class="content">{{ novel.content }}</div>
        
        <div class="comment-section">
            <h3>💬 آراء وقراءات الأعضاء ({{ novel.comments|length }})</h3>
            <form action="/novel/{{ novel.id }}/comment" method="POST">
                <input type="text" name="user_name" placeholder="اسمك المستعار" required>
                <select name="rating">
                    <option value="5">⭐⭐⭐⭐⭐ (ممتازة)</option>
                    <option value="4">⭐⭐⭐⭐ (جيدة جداً)</option>
                    <option value="3">⭐⭐⭐ (متوسطة)</option>
                </select>
                <textarea name="text" rows="3" placeholder="اكتب رأيك أو نقدك هنا..." required></textarea>
                <button type="submit">إرسال التعليق</button>
            </form>

            {% for comment in novel.comments[::-1] %}
            <div class="comment-box">
                <p>👤 <b>{{ comment.user_name }}</b> <span class="rating"> - تقييم: {{ comment.rating }}/5</span></p>
                <p>{{ comment.text }}</p>
                <small style="color: #999;">نُشر في: {{ comment.date_posted.strftime('%Y-%m-%d %H:%M') }}</small>
            </div>
            {% endfor %}
        </div>
    </div>
</body>
</html>
"""

# --- مسارات التحكم (Routes) ---

@app.route('/')
def index():
    novels = Novel.query.all()
    return render_template_string(INDEX_TEMPLATE, novels=novels)

@app.route('/login', methods=['GET', 'POST'])
def login():
    error = None
    if request.method == 'POST':
        password = request.form.get('password')
        if password == ADMIN_PASSWORD:
            session['is_admin'] = True
            return redirect('/')
        else:
            error = "كلمة المرور خاطئة!"
    return render_template_string(LOGIN_TEMPLATE, error=error)

@app.route('/logout')
def logout():
    session.pop('is_admin', None)
    return redirect('/')

@app.route('/add_novel', methods=['POST'])
def add_novel():
    # حماية المسار: منع أي شخص غير المدير من النشر
    if not session.get('is_admin'):
        return "غير مسموح لك بالنشر، يرجى تسجيل الدخول كمدير أولاً.", 403
        
    title = request.form.get('title')
    author = request.form.get('author')
    content = request.form.get('content')
    
    new_novel = Novel(title=title, author=author, content=content)
    db.session.add(new_novel)
    db.session.commit()
    return redirect('/')

@app.route('/novel/<int:novel_id>')
def view_novel(novel_id):
    novel = Novel.query.get_or_404(novel_id)
    return render_template_string(NOVEL_TEMPLATE, novel=novel)

@app.route('/novel/<int:novel_id>/comment', methods=['POST'])
def add_comment(novel_id):
    user_name = request.form.get('user_name')
    rating = int(request.form.get('rating'))
    text = request.form.get('text')
    
    new_comment = Comment(user_name=user_name, rating=rating, text=text, novel_id=novel_id)
    db.session.add(new_comment)
    db.session.commit()
    return redirect(f'/novel/{novel_id}')

if __name__ == '__main__':
    with app.app_context():
        db.create_all()  # إنشاء قاعدة البيانات تلقائياً
    app.run(debug=False)  # نمط جاهز للإنترنت والأمان
