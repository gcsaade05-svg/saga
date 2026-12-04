# Roadmap: levar o SAGA para o fluxo RIS/PACS

Pesquisa feita em 30/11/2026, depois da entrega de PMR3304.

## Como funciona num hospital

- **HIS/PEP**: cadastra o paciente e recebe o pedido médico.
- **RIS**: agenda o exame, controla a fila do setor e o laudo. O SAGA ocupa esse papel.
- **Modalidade**: o aparelho (tomógrafo, ressonância, raio X).
- **PACS**: guarda e distribui as imagens.

Fluxo padrão (IHE Radiology, perfil Scheduled Workflow):

1. Cadastro, pedido e agendamento circulam entre HIS e RIS em mensagens **HL7 v2** (ADT, ORM/OMI).
2. O RIS publica a **DICOM Modality Worklist (MWL)**; o aparelho puxa paciente e exame dela.
3. O aparelho informa início e fim pelo **MPPS** (Modality Performed Procedure Step) ao RIS e ao PACS.
4. As imagens vão ao PACS, que confirma por **Storage Commitment**.

Versão moderna em FHIR: `ServiceRequest` (pedido), `Appointment`, `Schedule`, `Slot`,
`ImagingStudy`. A RNDS do Ministério da Saúde também usa FHIR.

## O SAGA comparado ao padrão

| SAGA | Equivalente |
|---|---|
| SolicitacaoProcedimento | Pedido (HL7 ORM/OMI, FHIR ServiceRequest). Falta o **accession number**. |
| Agendamento | Scheduled Procedure Step, FHIR Appointment |
| Recurso do tipo equipamento | Modalidade, identificada por **AE Title**; agenda em Schedule/Slot |
| `inicio_realizado` / `fim_realizado` da AlocacaoRecurso | **MPPS**: o aparelho informa os horários, sem digitação |
| Cadastro próprio do paciente | Vir do HIS por HL7 ADT, com o número de prontuário do hospital |
| Prontuário no SAGA | O prontuário é do PEP; o SAGA só consulta |
| TipoProcedimento | Códigos TUSS (saúde suplementar) e SIGTAP (SUS) |

O SAGA não guarda imagens: liga agendamento e estudo no PACS pelo accession number.

## Etapas

1. Modelo: accession number, códigos TUSS/SIGTAP, AE Title em Recurso.
2. Ambiente de teste com **Orthanc** (PACS gratuito, plugin de worklist, API REST).
3. Publicar a worklist e receber o MPPS (`pydicom`, `pynetdicom`).
4. Interface HL7 v2 (`hl7apy`) para cadastro e pedidos; API FHIR (`fhir.resources`).

## Regulação

- **Anvisa, RDC 657/2022**: software só de agenda, marcação e prontuário não é dispositivo
  médico. Se recomendar exames ou fizer triagem automática, passa a ser regulado.
- **LGPD**: dado de saúde é sensível. Criptografia, controle de acesso, trilha de auditoria
  de quem acessou o quê, contrato com o hospital definindo o controlador.

## Assistente de IA local

Começar com um modelo pronto rodando localmente (ex.: Ollama) e RAG sobre o manual do
SAGA e os protocolos do hospital: explicar telas, orientar o uso, resumir a fila.
Sem dados de paciente no treinamento e sem recomendação clínica, para ficar fora da
RDC 657/2022. Treino com dados reais só anonimizados e com aprovação do hospital.

## Fontes

- IHE Scheduled Workflow: https://wiki.ihe.net/index.php/Scheduled_Workflow
- IHE Radiology Technical Framework Vol. 1: https://ihe.net/uploadedFiles/Documents/Radiology/IHE_RAD_TF_Vol1.pdf
- Enabling SWF on FHIR: https://wiki.ihe.net/index.php/Enabling_SWF_on_FHIR
- FHIR ImagingStudy: https://hl7.org/fhir/imagingstudy.html
- Anvisa, perguntas e respostas da RDC 657/2022: https://www.gov.br/anvisa/pt-br/assuntos/noticias-anvisa/2022/software-como-dispositivo-medico-perguntas-e-respostas/perguntas-respostas-rdc-657-de-2022-v1-01-09-2022.pdf/@@download/file
- RNDS: https://www.gov.br/saude/pt-br/composicao/seidigi/rnds
