Welcome to the tw-gerenciador-tarefas-spring wiki!

Script database for tests;

-----

CREATE DATABASE tw_gerenciador_tarefas;

USE tw_gerenciador_tarefas;

CREATE TABLE tar_tarefas
(
 tar_id INT PRIMARY KEY AUTO_INCREMENT,
 tar_titulo varchar(50) not null,
 tar_descricao varchar(100) default null,
 tar_data_expiracao date not null,
 tar_concluida bit default false
);

insert into tar_tarefas (tar_titulo,tar_descricao,tar_data_expiracao)
value('Tarefa 1','Descrição da tarefa 1',NOW());

select * from tar_tarefas;

create table usr_usuarios
(
	usr_id int primary key auto_increment,
    usr_email varchar(100) not null,
    usr_senha varchar(100) not null
);

select * from usr_usuarios;

ALTER TABLE tar_tarefas ADD COLUMN usr_id INT NOT NULL ;
ALTER TABLE tar_tarefas ADD CONSTRAINT fk_tar_tarefas_usr_usuarios FOREIGN KEY (usr_id) REFERENCES usr_usuarios(usr_id);

---
