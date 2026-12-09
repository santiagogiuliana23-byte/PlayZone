# PlayZone 🎮

Plataforma de jogos online em português, com visual roxo escuro, neon e layout responsivo.

## O que tem na plataforma
- 14 minijogos: Quiz Mania, Memória, Palavra Secreta, Desafio Rápido, Quebra-cabeça, Número Misterioso, 2048, Cobrinha, Corrida Infinita, Combine 3, Jogo da Velha, Pedra-Papel-Tesoura, Mente Matemática e Verdadeiro ou Falso.
- Categorias, busca de jogos, perfil, conquistas e ranking.
- Cadastro e login com Supabase Auth.
- Pontuações sincronizadas no Supabase para usuários autenticados; modo local continua disponível sem login.
- Interface adaptada para celular e computador.

## Arquivos
- `index.html`: estrutura da plataforma.
- `styles.css`: identidade visual e responsividade.
- `app.js`: navegação, minijogos, conta e integração Supabase.

## Banco de dados
O projeto usa o Supabase PlayZone. As tabelas `games`, `profiles` e `scores` têm políticas RLS. O frontend utiliza somente a chave publicável; nunca coloque uma chave service_role no navegador.

## Publicar gratuitamente pelo GitHub Pages
1. Abra **Settings** deste repositório.
2. Entre em **Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**.
4. Selecione `main` e `/ (root)), depois clique em **Save**.
5. Aguarde o endereço aparecer na página Pages.

> O ranking compartilhado exige conta. Sem login, a pontuação fica salva apenas no navegador.
