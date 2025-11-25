# Consultas con filtros

### Posts con más de 50 likes
db.posts.find({ likes: { $gt: 50 } });

### Posts con hashtag específico
db.posts.find({ hashtags: "#tech" });

### Posts en rango de fechas
db.posts.find({
  created_at: {
    $gte: ISODate("2024-06-01"),
    $lte: ISODate("2024-08-31")
  }
});
