# SocialNetDB – Tarea 4: Almacenamiento y Consultas en MongoDB

Este repositorio contiene la solución completa de la Tarea 4 del curso Big Data,
donde se implementa una base de datos NoSQL utilizando MongoDB para simular una
red social llamada **SocialNetDB**.

---

## 📌 Contenido del repositorio

SocialNetDB-Tarea4/
│
├── data/ # Datos en formato JSON
│ ├── users.json
│ ├── posts.json
│ └── comments.json
│
├── consultas/ # Consultas de MongoDB
│ ├── consultas_basicas.md
│ ├── consultas_filtros.md
│ ├── consultas_agregaciones.md
│
├── documentacion/ # Informe final
│ └── Informe_Tarea4_SocialNetDB.pdf
│
├── src/ # Scripts de generación de datos
│ ├── generate_data.js
│ └── generate_data.py
│
└── README.md


---

## 🚀 Descripción del proyecto

Este proyecto implementa una base de datos NoSQL orientada a documentos utilizando MongoDB 
para gestionar usuarios, publicaciones y comentarios de una red social.

Incluye:

✔ Importación de datos  
✔ Consultas CRUD  
✔ Consultas con filtros  
✔ Agregaciones  
✔ Análisis de resultados  
✔ Informe final  

---

## 🛠 Importación de datos en MongoDB

Desde terminal o CMD:

mongoimport --db SocialNetDB --collection users --file data/users.json --jsonArray
mongoimport --db SocialNetDB --collection posts --file data/posts.json --jsonArray
mongoimport --db SocialNetDB --collection comments --file data/comments.json --jsonArray


---

## 📚 Consultas incluidas

Las consultas están ubicadas en la carpeta `/consultas`, clasificadas en:

- Consultas básicas CRUD  
- Consultas con filtros y operadores  
- Agregaciones  

---

## 📄 Informe final

El documento **Informe_Tarea4_SocialNetDB.pdf** contiene:

- Ensayo NoSQL  
- Diseño de la base  
- Importación de datos  
- Consultas  
- Agregaciones  
- Resultados  
- Conclusiones  

---

## 👤 Autor

[Tu Emanuel Felipe Moreno Nieto]  
Curso: Big Data  
Año: 2025

---

