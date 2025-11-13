# prova-modulo2-BANCO-DE-DADOS

import sqlite3

banco = sqlite3.connect('alunos.db')
cursor = banco.cursor()

#cursor.execute('CREATE TABLE alunos(id Integer,nome Text,idade Integer,email Text)')
#cursor.execute("INSERT INTO alunos VALUES(1,'Kauã',15,'kaua1234@gmail.com')")
#cursor.execute("INSERT INTO alunos VALUES(3,'Isaac',12,'isaac2213@icloud.com')")
#cursor.execute("INSERT INTO alunos VALUES('4,'ezequiel',11,'ezequie666@mac.com)")
#cursor.execute("INSERT INTO alunos VALUES('5,'pedro',9,'Pedro213@outlook.com)")
cursor.execute("SELECT FROM * alunos WHERE id = 1")
cursor.execute("UPDATE alunos SET id = 2")
cursor.execute("DELETE FROM alunos WHERE id = 3")


banco.commit()



