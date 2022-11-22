![DB Schema](https://github.com/aselk1/DropBoxed/blob/main/pics/DB_Schema.png)


Table Users {
  id integer [primary key]
  email varchar [unique]
  password varchar
  username varchar [unique]
}

Table Files {
  id integer [primary key]
  name varchar
  desc varchar
  fileUrl varchar [unique]
  user_id int [ref: > Users.id]
  private boolean
}

Table Folders {
  id int [primary key]
  name varchar
  user_id int [ref: > Users.id]
  private boolean
}

Table Comments {
  id int [primary key]
  body varchar
  user_id int [ref: > Users.id]
  file_id int [ref: > Files.id]
}

Table FileAccess {
  file_id int [ref: > Files.id]
  user_id int [ref: > Users.id]
}

Table Friends {
  user1_id int [ref: > Users.id]
  user2_id int [ref: > Users.id]
}

Table FolderAccess {
  user_id int [ref: > Users.id]
  folder_id int [ref: > Folders.id]
}

Table FolderFiles {
  id int [primary key]
  folder_id int [ref: > Folders.id]
  file_id int [ref: > Files.id]
}
