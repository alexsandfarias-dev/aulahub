# AulaHub v0.6.1

Plataforma educacional de conteúdos e planejamento acadêmico do Prof. Alexsander Farias.

## AulaHub Studio

- Portal e painel acadêmico responsivos, com modos claro e escuro.
- Gestão de semestres, disciplinas, turmas e carga horária.
- Planejamento acadêmico previsto de 2027.1, com quatro disciplinas, sete turmas e 462 horas.
- Editor de aulas com planejamento semanal, busca, filtros e indicadores de progresso.
- Reutilização de conteúdo entre turmas, com cronogramas e atividades próprios.
- Exportação Markdown, impressão e PDF pelo navegador.
- Persistência local e backup/restauração JSON com validação.
- Núcleo Pedagógico: planos de ensino (base e por curso ou turma), unidades e tópicos ordenados, aulas vinculadas a tópicos, biblioteca de links e arquivos locais (até 10 MiB) e indicadores pedagógicos no painel.
- Importação de planos de ensino em PDF e DOCX (até 10 MiB): a leitura é feita no próprio navegador, sem enviar o conteúdo a servidores, e você revisa tudo antes de salvar, com opção de desfazer.
- Preenchimento da aula com o plano de ensino: o editor de aula sugere objetivos, conteúdo, metodologia, avaliação, referências e links a partir do plano e do tópico, com prévia por campo e desfazer. Há também um pedido pronto para copiar a um assistente de IA e a leitura da resposta colada, sem chamar nenhum serviço externo.
- Geração das aulas da turma em lote: a partir do plano e do calendário (início e fim do semestre, dias de aula, feriados, N1 e N2), monta a grade de aulas com revisão antes de gravar e Desfazer, distribuindo os tópicos na ordem do plano (um ou dois por aula) sem passar da carga horária da turma, com ajuste das junções na prévia. "Reorganizar aulas da turma" corrige aulas já gravadas, preservando o que o professor escreveu. Os parâmetros do calendário ficam só no navegador e não entram no backup quando não há calendário importado.
- Importação do calendário acadêmico (PDF, até 10 MiB, lido no navegador, sem envio): revisão editável com "Conferir" nos itens duvidosos, gravação com Desfazer, comparação ao reimportar, geração de aulas preenchida pelo calendário (início, dias sem aula, N1, N2, horas planejadas, semana acadêmica de segunda a domingo) e "Próximos prazos" do professor na Visão geral. O calendário entra no backup (esquema v4); a atualização guarda uma cópia dos dados anteriores e há "Exportar compatível com a versão anterior".

## Acesso

Endereço de publicação previsto: https://alexsandfarias-dev.github.io/aulahub/

O Studio usa o armazenamento do navegador. Guarde cópias dos backups em local seguro e evite registrar dados sensíveis de estudantes. Cada origem e perfil de navegador tem seus próprios dados; é possível importar um backup para transferir registros.

## Tecnologia

React, TypeScript, Vite, Tailwind CSS, React Router, Lucide e IndexedDB. Desenvolvimento orientado pelo SPECTION. Esta versão é estática e não exige autenticação remota.

As licenças das dependências distribuídas estão em [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) e [TAILWIND_LICENSE.txt](TAILWIND_LICENSE.txt).

## v0.1.1

Correções de segurança em Zod e nas dependências de desenvolvimento, e aprimoramento do contraste dos botões nos modos claro e escuro. Funcionalidades da versão inicial preservadas.
