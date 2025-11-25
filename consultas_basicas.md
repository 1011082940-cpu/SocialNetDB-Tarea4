# Consultas básicas (CRUD)

### Insertar documento
db.posts.insertOne({
  post_id: "p9999",
  user_id: "u1001",
  content: "Este es un post de prueba",
  hashtags: ["#test"],
  created_at: ISODate("2024-10-01T12:00:00Z"),
  reactions: { like: 10, love: 2, laugh: 1, sad: 0, angry: 0 },
  likes: 10,
  comments_count: 0,
  shared_count: 0
});

### Selección
db.posts.find().limit(5);

### Actualización
db.users.updateOne(
  { user_id: "u1001" },
  { $set: { bio: "Bio actualizada desde MongoDB" } }
);

### Eliminación
db.comments.deleteMany({ text: /spam/i });

