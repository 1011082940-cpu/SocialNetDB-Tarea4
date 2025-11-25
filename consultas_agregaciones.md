# Consultas con agregaciones

### Usuarios con más publicaciones
db.posts.aggregate([
  { $group: { _id: "$user_id", total_posts: { $sum: 1 } } },
  { $sort: { total_posts: -1 } }
]);

### Reacciones totales
db.posts.aggregate([
  { $group: {
      _id: null,
      like: { $sum: "$reactions.like" },
      love: { $sum: "$reactions.love" },
      laugh: { $sum: "$reactions.laugh" },
      sad: { $sum: "$reactions.sad" },
      angry: { $sum: "$reactions.angry" }
  }}
]);

### Hashtags más usados
db.posts.aggregate([
  { $unwind: "$hashtags" },
  { $group: { _id: "$hashtags", total: { $sum: 1 } } },
  { $sort: { total: -1 } },
  { $limit: 10 }
]);
