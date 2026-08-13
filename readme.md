# Allergy Bot Helper

Bot de Telegram y Whatsapp para gestionar alergias alimentarias. Permite a los usuarios registrar sus alergenos y consultar rápidamente si un producto o ingrediente es seguro, mediante comandos de texto o escaneo de fotos con OCR.

A Telegram and WhatsApp Bot to help you manage your allergies. You can register your allergens and quickly check if a product or ingredient is safe, using text commands and plain text or OCR scanning.

## Project Characteristics

- **Allergy Management**: register, list and delete allergies with simple commands (e.g. `/add`, `/list`, `/remove`).
- **Ingredient Query**: send a list of ingredients (text or photo) and the bot tells you if it contains allergens.
- **OCR with Google Vision**: scan product photos to extract ingredients automatically.
- **Persistent Sessions**: conversations are saved in MongoDB, survive restarts.
- **Share Access**: generate tokens for other users to check your allergies (read-only).
- **Bilingüe ES/EN**: automatically detects your language.

## Instalation

### Requirements

### Local Development

1. **Clona el repositorio**:

   ```bash
   git clone <repo-url>
   cd Allergy_BotHelper
   ```

2. **Configura las variables de entorno**:

   ```bash
   cp .env.example .env
   # Edita .env con tus valores
   ```

3. **Inicia MongoDB** (con Docker):

   ```bash
   docker run -d -p 27017:27017 \
     -e MONGO_INITDB_ROOT_USERNAME=root \
     -e MONGO_INITDB_ROOT_PASSWORD=password \
     -e MONGO_INITDB_DATABASE=Allergy_helper_db \
     --name mongodb mongo:7
   ```

4. **Ejecuta el bot**:
   ```bash
   dotnet run
   ```

### Docker

```bash
docker build -t allergy-bot .
docker run -d -p 8080:8080 --env-file .env allergy-bot
```

### Cloud Run (GCP)

```bash
# Build y push a Artifact Registry
gcloud builds submit --tag gcr.io/PROJECT_ID/allergy-bot
gcloud run deploy allergy-bot \
  --image gcr.io/PROJECT_ID/allergy-bot \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars TELEGRAM_API_KEY=...,WEBHOOK_URL=...,WEBHOOK_SECRET_TOKEN=...,MONGO_URI=...
```

## Configuration

Envrironment variables (see `.env.example`):

| Variable                         | Descripción                                                             | Default                     |
| -------------------------------- | ----------------------------------------------------------------------- | --------------------------- |
| `TELEGRAM_API_KEY`               | Telegram Bot's Token (Obtain it from @BotFather)                        | Required                    |
| `WEBHOOK_URL`                    | URL pública del webhook (ej: `https://your-domain.com/webhook`)         | Required                    |
| `WEBHOOK_SECRET_TOKEN`           | Secret token for validating Telegram requests                           | Required                    |
| `MONGO_URI`                      | Connection string de MongoDB                                            | `mongodb://localhost:27017` |
| `MONGO_INITDB_DATABASE`          | Name of the database                                                    | `Allergy_helper_db`         |
| `PORT`                           | HTTP port (Cloud Run inyects this automatically)                        | `8080`                      |
| `OCR_MODE`                       | OCR MODE: `stub` (plain text) o `google` (Google Vision)                | `stub`                      |
| `GOOGLE_APPLICATION_CREDENTIALS` | JSON path to the GCP credentials JSON file (only for `OCR_MODE=google`) | Opcional                    |

## Use

### Commands

#### Authentication

- `/start` — Show the main menu
- `/help` — Show the help menu with available commands
- `/login` — Logging as a owner (email + password) or guest (token shared)
- `/register` — Register as owner
- `/logout` — Logout
- `/cancel` — Cancel the current step

#### Allergies management (only owner)

- `/add <ingredientes>` — Add allergies. Accepts a single item or a comma-separated list:

  ```
  /add maní
  /add maní, trigo, leche
  ```

  The synonyms are canonicalized (e.g. `cacahuete` → `peanut`), and duplicates are ignored.

- `/listar` — Show your registered allergies with their canonical names:

  ```
  Tus alergias:
  • maní (peanut)
  • trigo (gluten)
  ```

- `/remove <ingredientes>` — Remove allergies:
  ```
  /remove maní
  /remove maní, trigo
  ```

#### Share access (only owner)

- `/share` — Generate a token for other users to query your allergies (read-only)
- `/revoke` — Revoke the current token

#### Consulta de ingredientes

- **Text**: Send any message without a command with ingredients:

  ```
  leche, huevo, harina
  ```

  The bot responds if it detects allergies or if it is safe.

- **Photo**: Send a photo of a product:
  - Without caption → queries the detected ingredients
  - With caption `/add` → adds the detected ingredients to your allergies
  - With another caption → combines your text + OCR to query

### Examples

**Register allergies**:

```
User: /add maní, trigo, leche
Bot: Allergies added: maní, trigo, leche
```

**Consult a product**:

```
User: leche, azúcar, cacao
Bot: Allergen detected: leche (leche)
```

**Scan a photo**:

```
[Send a photo of a product]
Bot: Allergen detected: maní (cacahuete, peanut)
```

## Architecture

### Stack

- **Language**: Go
- **Framework web**: net/http
- **Database**: MongoDB (sessions, users, tokens)
- **OCR**: Google Cloud Vision API (optional, stub by default)
- **Bot**: Telegram.Bot and WhatsApp
- **Deploy**: Docker + Cloud Run (serverless)

### Project Structure

```
src/
├─
```

### Design Decisions

- **MongoDB**: Session persistence, users and tokens. It allows scaling to multiple instances.
- **Webhook vs long-polling**: The bot exposes an HTTPS endpoint (`/webhook`) instead of polling. More efficient for Cloud Run.
- **Sesiones por chat**: Each chat has its own persistent session, allowing complex conversational flows.
- **Canonicalización de alergenos**: A vocabulary maps synonyms to canonical keys (e.g., `maní`, `cacahuete`, `peanut` → `peanut`).
- **OCR pluggable**: `OCR_MODE=stub` for development (no credentials), `OCR_MODE=google` for production.

## License

- To be defined
