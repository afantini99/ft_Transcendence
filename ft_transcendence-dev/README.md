# ft_transcendence

## 📝 Descrizione del Progetto
ft_transcendence è un'applicazione web multiplayer che combina un gioco Pong online con funzionalità social. Il progetto è costruito utilizzando una moderna architettura a microservizi con Django per il backend, Nginx per il frontend, PostgreSQL per il database, Redis per la gestione delle sessioni in tempo reale e un servizio blockchain per funzionalità aggiuntive.

## 🚀 Caratteristiche Principali
- 🎮 Gioco Pong multiplayer in tempo reale
- 👥 Sistema di autenticazione e profili utente
- 💬 Chat in tempo reale tra giocatori
- 🏆 Sistema di classifiche e statistiche
- 🔒 Autenticazione a due fattori
- 🌐 Interfaccia web responsive e moderna
- ⛓️ Integrazione con servizi blockchain

## 🛠️ Stack Tecnologico
- **Backend**: Django (Python)
- **Frontend**: HTML5, CSS3, JavaScript
- **Database**: PostgreSQL
- **Cache**: Redis
- **Web Server**: Nginx
- **Container**: Docker e Docker Compose
- **Blockchain Service**: Node.js

## 📋 Prerequisiti
- Docker e Docker Compose
- Git
- Make (opzionale)

## ⚙️ Configurazione
1. Clona il repository:
   ```bash
   git clone https://github.com/tuousername/ft_transcendence.git
   cd ft_transcendence
   ```

2. Crea un file `.env` nella root del progetto con le seguenti variabili:
   ```env
   POSTGRES_USER=your_postgres_user
   POSTGRES_PASSWORD=your_postgres_password
   POSTGRES_DB=transcendence_db
   REDIS_HOST=redis
   SECURE_SSL_REDIRECT=False
   CSRF_COOKIE_SECURE=False
   SESSION_COOKIE_SECURE=False
   DEBUG=True
   BLOCKCHAIN_SERVICE_TOKEN=your_token
   ```

3. Avvia i servizi con Docker Compose:
   ```bash
   docker-compose up --build
   ```

## 🌐 Accesso all'Applicazione
- Frontend: http://localhost:8080
- API Backend: http://localhost:8000
- Amministrazione Django: http://localhost:8000/admin

## 🔐 Sicurezza
- Implementazione di HTTPS/SSL
- Protezione CSRF
- Autenticazione a due fattori
- ModSecurity WAF configurato su Nginx

## 📦 Struttura del Progetto
```
ft_transcendence/
├── docker-compose.yml
├── docker-nginx/          # Configurazione e assets frontend
├── docker-django/         # Applicazione backend Django
├── docker-postgres/       # Configurazione database
├── docker-blockchain/     # Servizio blockchain
└── README.md
```

## 👥 Contribuire
Le pull request sono benvenute. Per modifiche importanti, apri prima un issue per discutere cosa vorresti cambiare.

## 📄 Licenza
Questo progetto è sotto licenza MIT - vedi il file [LICENSE](LICENSE) per i dettagli.

## 🤝 Autori
- Alberto Russo