# Meu StudyHub (versão coordenada pelo Claude)

Cópia de segurança do app publicado no claude.ai (artifact "Meu StudyHub").
Arquivo único: `index.html`. Ele usa os recursos do claude.ai (IA, banco de dados e conectores
Google Agenda, Google Drive e tarefas agendadas), então só funciona completo aberto pelo claude.ai.

Como funciona:
- Radar de concursos: lê as fichas "StudyHub info - <slug>" do Google Drive. A agenda só recebe os concursos que você escolhe estudar (botão Estudar).
- Fichas dos concursos: arquivos "StudyHub info - <slug>" no Google Drive, gravados pelas tarefas agendadas.
- Estudar: a tarefa "Montar concurso" grava "StudyHub concurso - <id>" no Drive e o app monta o plano.
- Perfil da banca: "StudyHub perfil banca - <id>" no Drive.

Esta branch não altera o projeto React da main.
