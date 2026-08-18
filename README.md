# Projeto_Integrador_II
Repositorio para etapa I


#  Sistema de Agendamento Online - CTBJ


O **Sistema de Agendamento Online** é uma plataforma desenvolvida para otimizar a reserva de espaços, equipamentos e atendimentos no **Colégio Técnico de Bom Jesus (CTBJ)**. O objetivo é eliminar conflitos de horários e digitalizar processos manuais.

---

##  Sumário

- [Funcionalidades](#-funcionalidades)
- [Público-Alvo](#-público-alvo)
- [Recursos Agendáveis](#-recursos-agend%C3%A1veis)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Arquitetura do Sistema](#-arquitetura-do-sistema)

---

##  Funcionalidades

###  Para Alunos e Professores
* **Cadastro/Login:** Integração com a matrícula institucional.
* **Painel de Controle:** Visualização de agendamentos ativos e históricos.
* **Busca de Horários:** Filtros por data, turno, bloco e tipo de recurso.
* **Reserva Rápida:** Agendamento com poucos cliques.
* **Cancelamento:** Opção de liberar o recurso de forma antecipada.

###  Para Administradores (Coordenação/TI)
* **Gestão de Recursos:** Cadastro, edição e bloqueio de salas ou equipamentos.
* **Relatórios de Uso:** Gráficos com os horários e locais mais requisitados.
* **Aprovação de Reservas:** Controle de recursos restritos (ex: Auditório).

---

##  Público-Alvo

1. **Professores:** Reserva de laboratórios, projetores e salas de vídeo.
2. **Alunos:** Agendamento de cabines de estudo e quadra poliesportiva.
3. **Servidores/Técnicos:** Controle e manutenção dos espaços físicos.

---

##  Recursos Agendáveis

| Recurso | Capacidade/Quantidade | Localização |
| :--- | :---: | :--- |
| Laboratório de Informática | 40 Máquinas | Bloco A |
| Laboratório de Biologia / Química | 25 Alunos | Bloco B |
| Auditório Central | 150 Assentos | Prédio Principal |
| Kits de Datashow/Projetor | 10 Unidades | Coordenação |
| Salas de Estudo Individual | 1 Pessoa | Biblioteca |

---

##  Tecnologias Utilizadas

O projeto foi construído utilizando as seguintes tecnologias:

* **Frontend:** HTML5, CSS3, JavaScript, Bootstrap 5 / React
* **Backend:** Node.js (Express) / Python (FastAPI/Django)
* **Banco de Dados:** PostgreSQL / MySQL
* **Autenticação:** JWT (JSON Web Tokens)

---

##  Arquitetura do Sistema

```text
[Cliente/Web] ---> [API Gateway / Rotas] ---> [Controladores (Regras de Negócio)]
                                                        |
                                                        v
                                              [Banco de Dados SQL]
```

---

