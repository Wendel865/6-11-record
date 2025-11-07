# 6-11-record
]
INSERT INTO usuarios (nome, email, idade)
VALUES ('Ana Silva', 'ana@email.com', 28);
SELECT * FROM usuarios;
SELECT * FROM usuarios WHERE nome = 'Ana Silva';

SELECT * FROM usuarios WHERE post = 'gree';
-- Criar tabela
CREATE TABLE posts (
    id SERIAL PRIMARY KEY,
    titulo TEXT,
    conteudo TEXT,
    categoria TEXT
);

-- Inserir dados
INSERT INTO posts (titulo, conteudo, categoria)
VALUES ('Post sobre sustentabilidade', 'Conteúdo do post...', 'gree');

-- Consultar posts da categoria 'gree'
SELECT * FROM posts WHERE categoria = 'gree';
