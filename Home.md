from flask import Flask, session, request, redirect, url_for, render_template
from flask_mysqldb import MySQL
import secrets
import os
import base64
from werkzeug.utils import secure_filename

app= Flask(__name__)
IMG_FOLDER= os.path.join('static', 'IMG')

app.config['MYSQL_HOST']= 'localhost'
app.config['MYSQL_USER']= 'root'
app.config['MYSQL_PASSWORD']= '1031941054'
app.config['MYSQL_DB']= 'y´gate'
app.static_url_path = '/static'
app.config['SECRET_KEY'] = secrets.token_hex(16)
app.config['UPLOAD_FOLDER']= IMG_FOLDER
app.config['UPLOAD_FOLDER'] = 'static'
mysql=MySQL(app)
@app.route("/")
def loby():
    return render_template("loby.html")
@app.route("/registro")
def registros():
    return render_template("registro.html")
@app.route('/registrouser', methods=['POST'])
def cliente():
    if request.method == 'POST':
        nombre = request.form['nombre']
        apellido = request.form['apellido']
        contraseña = request.form['contraseña']
        contraseñaR = request.form['contraseñaR']
        telefono = request.form['telefono']
        email= request.form['email']
        tipo_de_documento=request.form['tipo_documento']
        numero_de_documento=request.form['n_documento']
        
        if contraseña == contraseñaR:
            cursor = mysql.connection.cursor()
            cursor.execute('INSERT INTO usuarios (nombre,apellido,contraseña,email,telefono,tipo_de_documento,numero_de_documento) VALUES (%s, %s, %s, %s, %s,%s,%s)',(nombre,apellido,contraseña,email,telefono,tipo_de_documento,numero_de_documento))
            mysql.connection.commit()
            return redirect(url_for('loby'))
        else:
            return "Contraseñas distintas"
    else:
        return render_template("registro.html")    
@app.route("/sesion")
def sesion():
    return render_template("iniciar_sesion.html") 
@app.route("/login", methods=['POST'])
def login():
    if request.method == 'POST':
        email = request.form['email']
        contraseña = request.form['contraseña']
        cursor = mysql.connection.cursor()
        cursor.execute('SELECT nombre FROM usuarios WHERE email = %s  AND contraseña = %s', (email, contraseña))
        user = cursor.fetchone()
        if user:
            session['nombre_usuario'] = user[0]  
            return redirect(url_for('loby'))
        else:
            return 'Inicio de sesión no válido'
    
    return render_template('iniciar_sesion.html')
@app.route("/lobby")
def lobby():
    if 'nombre' in session:
        nombre = session['nombre']
        return f"Bienvenido, {nombre}!"
    else:
        return redirect(url_for('login'))
    
@app.route("/registro_tienda" , methods=['POST'])
def regstro_tienda():
    if request.method == 'POST':
      nombre = request.form['nombre']
      email= request.form['email']
      telefono = request.form['telefono']
      barrio = request.form['barrio']
      contraseña = request.form['contraseña']
      contraseña1= request.form['contraseña1']

      if contraseña == contraseña1:
            cursor = mysql.connection.cursor()
            cursor.execute('INSERT INTO colegios (nombre,email,telefono,barrio,contraseña) VALUES (%s, %s, %s, %s, %s)',(nombre,email,telefono,barrio,contraseña))
            mysql.connection.commit()
            return redirect(url_for('loby'))
      else:
         return "Contraseñas distintas"
    else: 
        return render_template("registro_tienda.html")    

@app.route("/registro_mn")
def registro_mn():
     return render_template("registro_tienda.html")

if __name__ == '__main__':
    app.run(debug=True)