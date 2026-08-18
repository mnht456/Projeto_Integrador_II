#  Especificação Técnica de Requisitos e Arquitetura

Este documento detalha os aspectos de engenharia de software, requisitos de infraestrutura, regras de negócio e restrições técnicas para a implementação do Sistema de Agendamento Online do Colégio Técnico de Bom Jesus (CTBJ).

---

##  1. Atores do Sistema (Users)

O sistema opera sob o modelo de Controle de Acesso Baseado em Funções (**RBAC - Role-Based Access Control**), mapeando os seguintes perfis:

*   **`ROLE_STUDENT` (Discente):** Usuário final com permissões restritas a recursos de estudo individual e áreas comuns (ex: cabines da biblioteca, quadra).
*   **`ROLE_TEACHER` (Docente):** Usuário com permissão para reserva de salas de aula, laboratórios avançados e equipamentos pedagógicos portáteis.
*   **`ROLE_STAFF` (Técnico/Administrativo):** Responsável pela liberação física de chaves/equipamentos e triagem preliminar de conflitos.
*   **`ROLE_ADMIN` (Administrador de TI/Coordenação):** Controle total sobre a infraestrutura do sistema, janelas de manutenção, parametrização de regras e auditoria logs.

---

##  2. Requisitos de Hardware e Software

###  2.1. Infraestrutura de Software (Stack Tecnológica)
*   **Ambiente de Execução/Backend:** Node.js (v20+ LTS) com TypeScript ou Python (v3.11+) com FastAPI.
*   **Camada de Persistência (Database):** PostgreSQL (v15+) com suporte a transações ACID estritas.
*   **Camada de Cache / Broker:** Redis (v7.0+) para gerenciamento de sessões, *rate limiting* e travas de concorrência.
*   **Interface Gráfica (Frontend):** React (v18+) ou Vue.js (v3) utilizando Tailwind CSS e arquitetura SPA (Single Page Application).
*   **Conteinerização:** Docker (v25+) e Docker Compose para padronização dos ambientes de desenvolvimento e produção.

###  2.2. Infraestrutura de Hardware Mínima

#### Servidor de Aplicação & Banco de Dados (On-Premises ou Cloud)
*   **Processador (vCPU):** Mínimo de 4 núcleos com arquitetura x86_64.
*   **Memória RAM:** Mínimo de 8 GB (Recomendado 16 GB se o banco de dados residir no mesmo host).
*   **Armazenamento:** 40 GB SSD (NVMe prioritariamente) com suporte a IOPS elevado para escrita de logs.

#### Dispositivos dos Usuários (Clientes)
*   **Desktop/Mobile:** Qualquer dispositivo capaz de executar navegadores baseados em Chromium (v110+) ou Safari (v16+) com suporte a JavaScript ES6.

---

##  3. Requisitos Funcionais (RF) e Funcionalidades Detalhadas

Os requisitos funcionais estão estruturados com foco na automação e prevenção de falhas de agendamento simultâneo.

###  Gerenciamento de Acesso e Autenticação
*   **RF-001:** O sistema deve integrar-se ao banco de dados institucional (via LDAP, OAuth2 ou API interna do SIGAA) para validar a matrícula/vínculo ativo no CTBJ.
*   **RF-002:** O sistema deve implementar tokens JWT (JSON Web Tokens) expiráveis (1 hora) e mecanismos de *Refresh Token* seguro armazenados via `HttpOnly Cookies`.

###  Motores de Agendamento e Reservas
*   **RF-003:** O usuário deve ser capaz de buscar a disponibilidade de recursos filtrando por **Data**, **Turno** (Manhã, Tarde, Noite), **Bloco** e **Tipo de Equipamento**.
*   **RF-004:** O sistema deve processar a reserva de um recurso de forma atômica utilizando travas exclusivas (*pessimistic locking*) no banco de dados para evitar *Overbooking* (duplo agendamento).
*   **RF-005:** O sistema deve enviar uma notificação assíncrona (via E-mail/SMTP e Webhooks) contendo a confirmação, o código identificador (UUID) e um arquivo de calendário `.ics`.

###  Painel Administrativo e Métricas
*   **RF-006:** O administrador deve ter a capacidade de bloquear datas específicas no calendário (manutenções, feriados) impedindo agendamentos automáticos.
*   **RF-007:** O sistema deve gerar relatórios consolidados em formatos estruturados (`.csv`, `.json`) e relatórios paginados em PDF detalhando a taxa de ociosidade de cada laboratório.

---

##  4. Requisitos Não Funcionais (RNF)

Os atributos de qualidade garantem a robustez, segurança e estabilidade da plataforma em produção.

*   **RNF-001 (Concorrência e Performance):** O sistema deve ser capaz de suportar até 200 requisições simultâneas por segundo (RPS) sem degradação do tempo de resposta acima de 1.5 segundos nas rotas de busca de horários.
*   **RNF-002 (Disponibilidade):** A arquitetura deve garantir um SLA de disponibilidade de 99.5% durante o período letivo.
*   **RNF-003 (Segurança da Informação):** Todo o tráfego de dados deve ser criptografado em trânsito utilizando o protocolo estrito **TLS 1.3 (HTTPS)**. Senhas locais (caso existam) devem ser hasheadas usando o algoritmo `Argon2id` ou `BCrypt` com fator de custo mínimo de 12.
*   **RNF-004 (Auditoria e Logs):** O sistema deve manter logs imutáveis de todas as operações de criação, alteração e cancelamento de reservas por pelo menos 5 anos, registrando: ID do Usuário, Timestamp UTC, IP de origem e Payload modificado (LGPD Compliance).
*   **RNF-005 (Responsividade):** A interface do usuário deve se adaptar de forma fluida a resoluções de tela que variam de 320px (smartphones verticais) a 1920px (monitores Full HD).

---

##  5. Regras de Negócio e Condições (Business Rules)

As regras abaixo ditam o comportamento lógico do algoritmo e impedem o uso indevido da infraestrutura do colégio.

*   **RN-001 (Antecedência Mínima/Máxima):** Agendamentos de laboratórios só podem ser realizados com no mínimo 24 horas de antecedência e no máximo 15 dias de antecedência da data do evento.
*   **RN-002 (Limite de Ocupação por Vínculo):** Um aluno (`ROLE_STUDENT`) não pode possuir mais de 2 agendamentos ativos ou concorrentes no sistema ao mesmo tempo.
*   **RN-003 (Aprovação Especial):** Recursos classificados como "Críticos" (ex: Auditório Central, Laboratório de Química Avançado) exigem aprovação manual via fluxo de trabalho da coordenação (`ROLE_ADMIN` ou `ROLE_STAFF`) no prazo de 48 horas, caso contrário a pré-reserva é expirada pelo sistema.
*   **RN-004 (Política de No-Show/Penalidade):** Se o usuário não retirar a chave/equipamento até 20 minutos após o horário inicial agendado, o sistema deve executar uma *cron job* para alterar o status da reserva para `CANCELADO_POR_AUSENCIA` e liberar automaticamente o recurso para a comunidade.
*   **RN-005 (Restrição de Turno Escolar):** Alunos matriculados no turno da manhã só podem agendar cabines de estudo no contraturno (tarde/noite), salvo justificativa pedagógica validada pela coordenação.

---

##  6. Matriz de Rastreabilidade Simplificada

| ID Requisito | Tipo | Descrição Curta | Ator Principal | Dependência |
| :--- | :---: | :--- | :--- | :--- |
| **RF-001** | Funcional | Integração Autenticação Institucional | Todos | Nenhuma |
| **RF-003** | Funcional | Busca de Recursos Disponíveis | `STUDENT`, `TEACHER` | RF-001 |
| **RF-004** | Funcional | Isolamento de Transação (Anti-Concorrência) | Sistema (Backend) | RN-001, RN-002 |
| **RN-004** | Regra | Cancelamento por *No-Show* | Sistema (Worker) | RF-004 |
| **RNF-003** | Não Func. | Criptografia TLS 1.3 / HTTPS | Infraestrutura | Nenhuma |

---
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     
