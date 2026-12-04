# SAGA: contexto para o Claude Code

Sistema de Agendamento e Gestão Assistencial. Nasceu como trabalho de PMR3304
(Sistemas de Informação, Poli-USP, 2026) do grupo Gabriel Crisci Saade, João
Rodriguez Santoro e Kenzo Hideshima Arakawa. O trabalho já foi apresentado e
entregue. Agora o objetivo é evoluir o SAGA para uso real em hospital, alinhado
ao fluxo RIS/PACS (veja `documentos/roadmap_ris_pacs.md`).

## Como falar com o Gabriel

- Sempre em português.
- Não use travessões (—) em textos, mensagens, commits ou documentos.
- Explique de forma direta; ele é aluno de Mecatrônica, aprendeu Django e React na disciplina.

## Stack

- Back-end: Django 5 + Django REST Framework. Autenticação por sessão do Django
  (`SessionAuthentication`, logout por POST, CSRF no cabeçalho `X-CSRFToken`).
  Perfis são grupos do Django com permissões.
- Front-end: React 19 + Vite + react-router, estilo em Sass (`frontend/src/estilo.scss`),
  Google Fonts e Font Awesome por CDN.
- Banco: SQLite local; PostgreSQL na publicação (Render, `render.yaml`, `build.sh`),
  escolhido por `DATABASE_URL` via `dj-database-url`.
- Só dados sintéticos (`python manage.py seed`). Nunca usar dados reais de paciente.

## Mapa do código

- `saga/settings.py`, `saga/urls.py`: configuração e rotas raiz (`/api/v1/`, `/api/v1/auth/`, SPA).
- `core/models.py`: modelo de dados (DER v1.2). Recurso único para sala e equipamento;
  `AlocacaoRecurso` é a tabela n:n agendamento x recurso com janela planejada e realizada;
  `Medico` NÃO é recurso; disponibilidade fica em `RequisitoProcedimento` + `DiaDisponibilidade`;
  solicitação de exame/cirurgia precisa ser aprovada (`aprovada`) antes de usar recurso;
  prontuário é atributo do agendamento (`prontuario_liberado`, `prontuario_acessado_em`).
- `core/servicos.py`: regras de negócio. `criar_agendamento` (atômico, levanta
  `JanelaOcupada` que vira HTTP 409), `combinacao_livre`, `escolher_medico`,
  `painel_ocupacao` (tabela cruzada recurso x dia com totais, GROUP BY no banco),
  `janelas_ociosas`, `encaixar`.
- `api/`: views genéricas do DRF, serializers, `permissions.py` (EhPaciente, EhMedico,
  EhEnfermeiro, PermissaoRequerida), `excecoes.py`.
- `accounts/`: login, logout, cadastro, grupos (`grupos.py`) e sinal que põe o usuário no grupo.
- `core/management/commands/`: `seed.py` (dados sintéticos) e `ocupacao.py` (painel no terminal).
- `frontend/src/`: `App.jsx` (rotas), `api.js` (fetch + CSRF), `paginas/{paciente,medico,enfermeiro}`.
- `documentos/`: DER (XML do DBDesigner), apresentação final, roteiro, guia da arguição e roadmap.

## Comandos

```bash
python manage.py migrate
python manage.py seed            # --limpar para recomeçar
python manage.py runserver       # API na 8000
python manage.py test core       # 31 testes
python manage.py ocupacao --dias 7
cd frontend && npm install && npm run dev   # site na 5173, proxy /api -> 8000
```

No Windows, `iniciar.bat` faz tudo e `reiniciar_dados.bat` recria os dados.

## Convenções

- Manter o estilo ensinado nas aulas de PMR3304: apps `accounts`, `api`, `core`;
  views genéricas; regras de negócio em `core/servicos.py`, não nas views.
- Valores derivados (atraso, ociosidade, totais) são calculados, nunca gravados.
- Toda mudança de modelo vem com migration (`makemigrations`) e teste em `core/tests.py`.
- Rodar `python manage.py test core` antes de dar um trabalho por concluído.

## Próximos passos (roadmap)

Detalhes em `documentos/roadmap_ris_pacs.md`. Em resumo: accession number,
códigos TUSS/SIGTAP, AE Title nas modalidades, DICOM Modality Worklist e MPPS
(pydicom/pynetdicom, testando com Orthanc), interface HL7 v2 e API FHIR, LGPD.
Depois, um assistente de IA local (RAG sobre manual e protocolos, sem dados de
paciente e sem recomendação clínica, para não virar dispositivo médico pela RDC 657/2022).
