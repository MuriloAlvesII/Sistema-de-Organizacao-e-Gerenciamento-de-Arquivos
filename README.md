# SOGA - Sistema de Organização e Gerenciamento de Arquivos

Integrantes: Pedro Lucas Alves Fernandes - Pedro Emanuel do Nascimento Lima - Murilo Alves de Lima - Kauã Fernandes do Rêgo

Trilha escolhida: Outra (já comentamos com o senhor em sala e o senhor aceitou a proposta)

Problema: Hoje em dia, as instituições lidam com uma quantidade enorme de documentos e processos espalhados em vários lugares diferentes, tanto em pastas físicas, caixas e armários quanto em pastas no computador. Como cada tipo de arquivo acaba sendo organizado de um jeito (por setor, ano ou categoria), achar uma informação vira uma tarefa demorada. Muitas vezes, ninguém sabe ao certo onde o documento foi guardado, com quem ele está ou quais outros arquivos fazem parte daquele mesmo assunto. Na prática, isso obriga as pessoas a procurarem manualmente de pasta em pasta e faz com que a equipe dependa muito da memória de cada funcionário para encontrar o que precisa, além de dificultar o controle de quem acessou ou mexeu nos arquivos.

Para resolver esse problema, o SOGA centraliza as informações de todos os documentos em um único lugar, funcionando com base em três ideias principais: memória, localização e descoberta. No sistema, é possível cadastrar cada arquivo com suas características, o setor responsável e o lugar exato onde ele está guardado. Ele também permite ligar documentos que fazem parte de um mesmo processo e facilita a pesquisa mesmo quando a pessoa não lembra o nome ou o código exato do arquivo, bastando buscar pelo assunto, setor ou ano. Para garantir a segurança, o SOGA controla quem pode acessar cada informação através de níveis de permissão (incluindo pedidos de autorização para arquivos restritos) e registra um histórico de tudo o que foi feito com o documento. Com isso, a equipe deixa de depender da memória de cada funcionário e passa a encontrar o que precisa de forma rápida, organizada e segura.


Categorias
<img width="1917" height="1078" alt="Captura de tela 2026-11-18 213013" src="https://github.com/user-attachments/assets/18bceae1-6ba9-4b42-8a12-7838efdd0ccc" />

arquivos cadastrados
<img width="1917" height="1078" alt="Captura de tela 2026-11-18 212958" src="https://github.com/user-attachments/assets/04340f62-a548-4e9d-b165-194cec2a11ba" />

Cadastro de usuário
<img width="1917" height="1078" alt="Captura de tela 2026-11-18 212700" src="https://github.com/user-attachments/assets/7bb5b51c-4771-4b41-aeda-be496993c9cd" />

Login
<img width="1917" height="1078" alt="Captura de tela 2026-11-18 212624" src="https://github.com/user-attachments/assets/548e652b-fd9b-480e-9f20-7f7dc53f7232" />

Detalhe do arquivo
<img width="1916" height="1030" alt="Captura de tela 2026-11-18 215502" src="https://github.com/user-attachments/assets/1bf29570-4aad-4d1f-8781-8c474b0fcbcc" />

Editar arquivo
<img width="1917" height="1027" alt="Captura de tela 2026-11-18 215632" src="https://github.com/user-attachments/assets/3eaba769-e5e8-4883-9f8e-c30a63dc66fb" />


Quando solicitamos a IA para fazer o sistema (usamos o Gemini) coloquei ele na plataforma google sites, nele não banco de dados nem as coisas que deveria salvar, nele basicamente só tem o HTML, CSS e o Javascript.

Modelagem do banco (Fizemos no Drawio):<img width="1160" height="925" alt="Captura de tela 2026-11-18 230517" src="https://github.com/user-attachments/assets/dfb2c438-bf89-4855-85ae-e94a2e47d1e0"/>

Link do protótipo no google sites: https://sites.google.com/escolar.ifrn.edu.br/soga/full-page-embed

## Como usamos IA

* **Ferramenta utilizada:** Google Gemini (para geração dos protótipos visuais das telas e estruturação inicial em HTML/CSS/JS hospedada no Google Sites).
* **Prompt utilizado:** *"Crie as telas de um Sistema de Organização e Gerenciamento de Arquivos (SOGA) com design minimalista, paleta de cores em roxo (#6A0DAD) e preto (#0A0A0A), contendo tela de Login, Cadastro de Usuário, Listagem de Arquivos com busca/filtro, Cadastro de Arquivo e Detalhes do Arquivo."*
* **O que ficou:** A identidade visual em roxo e branco, a estrutura dos cards com borda superior roxa, o cabeçalho de navegação (Arquivos e Categorias), o rodapé institucional e a organização das tabelas de listagem.
* **O que mudou:** Ajustamos manualmente a logo oval "SOGA", corrigimos deformações no texto do subtítulo, alteramos o link da tela de login para *"Não tem uma conta? Cadastre-se"*, removemos animações exageradas nos botões e integramos as telas em HTML/CSS/JS no Google Sites apenas como protótipo navegável (sem banco de dados nesta etapa).
