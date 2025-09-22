# 🚀 Demo Gateway con Microservizi e Docker Stack

Questo progetto mostra un esempio di **architettura a microservizi** con:
- **Spring Cloud Gateway** come API Gateway.
- Due servizi indipendenti (**User Service** e **Order Service**).
- Deploy tramite **Docker Stack** e **Dockerfile** per ogni servizio.

---

## 🎯 Obiettivi del progetto
- Dimostrare il funzionamento di un **API Gateway** che smista le richieste ai microservizi.
- Mostrare come containerizzare i servizi con **Dockerfile**.
- Far vedere come eseguire il tutto in ambiente orchestrato con **Docker Swarm** (`docker stack`).

---

## ⚙️ Setup e Deploy

### 1. Build delle immagini (uno per servizio)
```bash
docker build -t app-gateway ./gateway
docker build -t app-user ./service-user
docker build -t app-order ./service-order
```

### 2. Inizializza Docker Swarm (solo la prima volta)
```bash
docker swarm init
```

### 3. Deploy dello stack
⚠️ Nota: `docker stack deploy` non supporta `build`, quindi è necessario creare prima le immagini.

```bash
docker stack deploy -c docker-stack.yml app
```

### 4. Controllo stato stack e servizi
```bash
docker stack ls
docker stack services app
```

---

## 🌍 Test delle API
- `http://localhost:8080/users` → Gateway → User Service
- `http://localhost:8080/orders` → Gateway → Order Service

---

## 📊 Architettura

```plaintext
          Client
            |
            v
      +-------------+
      | API Gateway |
      +-------------+
         /       \
        v         v
+----------------+   +----------------+
|  User Service  |   | Order Service  |
+----------------+   +----------------+
```

---

## 📝 Note
- Ogni servizio ha il proprio **Dockerfile** per la build.
- Lo stack è gestito tramite `docker stack` e gira su Docker Swarm.
