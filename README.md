# SyncTime 💇

Agenda compartilhada para salões de beleza, feita como PWA (pode ser instalada no celular).
Projeto Integrado do curso de Análise e Desenvolvimento de Sistemas.

Shared appointment calendar for beauty salons, built as a PWA (can be installed on a mobile phone).
Integrated project for the Systems Analysis and Development course.

## Funcionalidades/Features

- **Agenda compartilhada** entre as atendentes, atualizada em tempo real
- **Login rápido com PIN** para cada atendente
- **Disponibilidade**: veja quem está livre em cada dia, filtrando por profissão
- **Indisponibilidades**: marque uma atendente como ausente no dia ou em um horário
- **Clientes**: cadastro com nome, telefone e observações
- **Relatório por atendente**, protegido pelo PIN da dona
- **Despesas** fixas e variáveis, para comparar com o faturamento

- **Shared schedule** among staff members, updated in real time
- **Quick login via PIN** for each staff member
- **Availability**: see who is free on any given day, with filtering by profession
- **Unavailability**: mark a staff member as absent for the day or for specific time slots
- **Clients**: registry including names, phone numbers, and notes
- **Reports by staff member**, protected by the owner’s PIN
- **Fixed and variable expenses**, for comparison against revenue

## Ferramentas/Tools

- HTML, CSS e JavaScript (sem frameworks)
- Firebase Authentication (login anônimo) e Cloud Firestore (banco em tempo real)
- PWA: manifest e service worker

- HTML, CSS, and JavaScript (without frameworks)
- Firebase Authentication (anonymous login) and Cloud Firestore (real-time database)
- PWA: manifest and service worker

## Como rodar/How To Run

1. Crie um projeto no [Firebase](https://console.firebase.google.com) com Authentication (anônimo) e Firestore ativados.
2. Copie `firebase-config.example.js` para `firebase-config.js` e preencha com os dados do seu projeto.
3. Rode com um servidor local (por exemplo, a extensão Live Server do VS Code) e abra `index.html`.

1. Create a project in [Firebase](https://console.firebase.google.com) with Authentication (anonymous) and Firestore enabled.
2. Copy `firebase-config.example.js` to `firebase-config.js` and fill it in with your project's details.
3. Run using a local server (for example, the Live Server extension for VS Code) and open `index.html`.

## Criador/Creator

- Guilherme Medina