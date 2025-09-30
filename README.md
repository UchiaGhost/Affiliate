[README.md](https://github.com/user-attachments/files/22617707/README.md)
# Facebook Affiliate Auto-Post n8n Workflow

Ein vollautomatisierter n8n-Workflow für das Posting von Affiliate-Produkten auf Facebook mit KI-generierten Texten.

## 🎯 Funktionsumfang

- **Webhook-Empfang**: Automatische Verarbeitung von Produktdaten aus Affiliate-Plattformen
- **Intelligente Speicherung**: n8n Data Store mit deduplizierung über unique keys
- **Geplante Veröffentlichungen**: 3 feste Zeitpunkte + zufällige zusätzliche Posts
- **KI-Textgenerierung**: OpenAI GPT-4o-mini für verkaufsstarke Facebook-Posts
- **Facebook Integration**: Direkte API-Anbindung an Facebook Graph API
- **Fehlerbehandlung**: Umfassendes Logging und Fehlerbehandlung

## 📋 Voraussetzungen

### System-Anforderungen
- n8n Version 1.0+ (getestet mit n8n Cloud und Self-hosted)
- Node.js 18+ (bei Self-hosted Installation)

### Accounts & Zugriff
- Facebook-Seiten-Admin-Rechte
- Facebook Developer App
- OpenAI API Account (oder Alternative LLM-Provider)
- n8n Account mit Data Store Zugriff

### API Keys & Tokens
- `FB_PAGE_ACCESS_TOKEN`: Lang-lebiges Facebook Page Access Token
- `FB_PAGE_ID`: Facebook Page ID
- `OPENAI_API_KEY`: OpenAI API Key

## 🔧 Facebook Graph API Einrichtung

### 1. Facebook App erstellen
1. Gehe zu [Facebook Developers](https://developers.facebook.com/)
2. Erstelle eine neue App → "Business" → "Facebook Login"
3. Füge "Facebook Login" als Produkt hinzu
4. Gehe zu "App Settings" → "Basic" und notiere deine `App ID`

### 2. Page Access Token generieren
```bash
# 1. User Access Token (kurz-lebig)
curl -X GET "https://graph.facebook.com/oauth/access_token?client_id=YOUR_APP_ID&client_secret=YOUR_APP_SECRET&grant_type=client_credentials"

# 2. Lang-lebiges User Token
curl -X GET "https://graph.facebook.com/oauth/access_token?grant_type=fb_exchange_token&client_id=YOUR_APP_ID&client_secret=YOUR_APP_SECRET&fb_exchange_token=SHORT_LIVED_TOKEN"

# 3. Page Access Token
curl -X GET "https://graph.facebook.com/v21.0/me/accounts?access_token=LONG_LIVED_USER_TOKEN"
```

### 3. PAGE_ID ermitteln
```bash
curl -X GET "https://graph.facebook.com/v21.0/me/accounts?access_token=YOUR_PAGE_TOKEN"
```

### 4. Token-Test
```bash
# Test-Post erstellen
curl -X POST "https://graph.facebook.com/v21.0/YOUR_PAGE_ID/feed" \
  -H "Authorization: Bearer YOUR_PAGE_TOKEN" \
  -d "message=Test Post von n8n Workflow"
```

## 🚀 Workflow Installation

### 1. Workflow importieren
1. Öffne n8n und gehe zu "Workflows"
2. Klicke "Import from File"
3. Wähle `workflows/affiliate_fb_auto_post.json`
4. Bestätige den Import

### 2. Environment Variablen setzen
In n8n Settings → Environment Variables:

```bash
FB_PAGE_ACCESS_TOKEN=EAAxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
FB_PAGE_ID=1234567890123456
OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 3. Data Store initialisieren
1. Gehe zu "Data" → "Data Store"
2. Erstelle Collection: `products`
3. Konfiguriere Key Field: `key`

## ⚙️ Node-für-Node Konfiguration

### Webhook_Affiliate_In
![Screenshot Platzhalter: Webhook Node Konfiguration]
- **HTTP Method**: POST
- **Path**: `/affiliate-in`
- **Response Mode**: Response Node
- **Webhook URL**: `https://your-n8n-instance.com/webhook/affiliate-in`

**Test mit curl:**
```bash
curl -X POST "https://your-n8n-instance.com/webhook/affiliate-in" \
  -H "Content-Type: application/json" \
  -d @schemas/sample_webhook_payload.json
```

### Validate_And_Normalize
![Screenshot Platzhalter: Function Node Code]
- **Code**: Automatisch konfiguriert
- **Validierung**: Pflichtfelder (title, description, affiliate_url)
- **Normalisierung**: Textlängen, Datentypen, unique key generation

### Upsert_Product
![Screenshot Platzhalter: Data Store Node]
- **Operation**: Upsert
- **Collection**: `products`
- **Key Field**: `key`
- **Fields**: Alle Produktfelder + `updated_at`, `key`

### Cron Nodes (Morning/Midday/Evening/RandomWindow)
![Screenshot Platzhalter: Cron Node Einstellungen]
- **Timezone**: Europe/Berlin
- **Expressions**:
  - Morning: `30 8 * * *` (08:30)
  - Midday: `30 12 * * *` (12:30)
  - Evening: `30 19 * * *` (19:30)
  - RandomWindow: `0 9-21/4 * * *` (alle 4h 09:00-21:00)

### Random_Gate
![Screenshot Platzhalter: Function Node Random Gate]
- **Wahrscheinlichkeit**: 30% Durchgangsrate
- **Zweck**: Zusätzliche zufällige Posts pro Tag

### Fetch_Latest_Product
![Screenshot Platzhalter: Data Store Fetch]
- **Operation**: GetAll
- **Collection**: `products`
- **Limit**: 1
- **Sort**: `updated_at DESC`

### LLM_Generate_Facebook_Post
![Screenshot Platzhalter: OpenAI Node Konfiguration]
- **Model**: `gpt-4o-mini`
- **Temperature**: 0.7
- **Max Tokens**: 500
- **System Prompt**: Hart verdrahtet (Performance-Copywriter)
- **User Prompt**: JSON der Produktdaten

### Build_Facebook_Payload
![Screenshot Platzhalter: Function Node Payload Builder]
- **Input**: LLM-Text + Produktdaten
- **Output**: Facebook API Payload
- **PAGE_ID**: Aus Environment Variable

### Facebook_Publish
![Screenshot Platzhalter: HTTP Request Node]
- **Method**: POST
- **URL**: `https://graph.facebook.com/v21.0/{{ $json.PAGE_ID }}/feed`
- **Headers**: `Authorization: Bearer {{ $env.FB_PAGE_ACCESS_TOKEN }}`
- **Body**: `message`, `link` (form-urlencoded)

## 🧪 End-to-End Tests

### 1. Webhook-Test
```bash
# Test mit Sample-Payload
curl -X POST "https://your-n8n-instance.com/webhook/affiliate-in" \
  -H "Content-Type: application/json" \
  -d @schemas/sample_webhook_payload.json

# Erwartete Antwort:
{"status": "ok"}
```

### 2. Manueller Cron-Test
1. Gehe zum Workflow
2. Klicke auf einen Cron-Node
3. "Execute Once" auswählen
4. Prüfe Execution Log auf Erfolg

### 3. Fehler-Test
```bash
# Falscher Token testen
curl -X POST "https://graph.facebook.com/v21.0/YOUR_PAGE_ID/feed" \
  -H "Authorization: Bearer INVALID_TOKEN" \
  -d "message=Test"
```

## 🔄 Andere LLMs

### Anthropic Claude
Ersetze `LLM_Generate_Facebook_Post` Node:
- **Node Type**: HTTP Request
- **URL**: `https://api.anthropic.com/v1/messages`
- **Headers**: `Authorization: Bearer YOUR_CLAUDE_KEY`, `Content-Type: application/json`
- **Body**: 
```json
{
  "model": "claude-3-haiku-20240307",
  "max_tokens": 500,
  "messages": [
    {
      "role": "user", 
      "content": "{{ JSON.stringify($json, null, 2) }}"
    }
  ]
}
```

### Google Gemini
- **Node Type**: HTTP Request
- **URL**: `https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent`
- **Headers**: `Authorization: Bearer YOUR_GEMINI_KEY`

## 🖼️ Optionale Erweiterungen

### Bild-Upload Flow
Erweitere `Build_Facebook_Payload` für Media-Upload:

```javascript
// Wenn image_url vorhanden
if (product.image_url) {
  // 1. Upload zu /photos
  const mediaResponse = await $http.request({
    method: 'POST',
    url: `https://graph.facebook.com/v21.0/${pageId}/photos`,
    headers: { 'Authorization': `Bearer ${token}` },
    data: { url: product.image_url, published: false }
  });
  
  // 2. /feed mit attached_media
  return [{
    json: {
      message: postText,
      attached_media: [{ media_fbid: mediaResponse.id }]
    }
  }];
}
```

### Deduplizierung
Erweitere `Fetch_Latest_Product`:
```javascript
// Nicht dasselbe Produkt 2x am Tag posten
const today = new Date().toISOString().split('T')[0];
const lastPost = await $dataStore.getItem('last_posts', today);
if (lastPost && lastPost.productKey === product.key) {
  return []; // Überspringen
}
```

## 🔒 Sicherheit & Compliance

### Token-Sicherheit
- ✅ Environment Variables verwenden
- ✅ Regelmäßige Token-Rotation
- ✅ Minimale Berechtigungen (nur `pages_manage_posts`)

### Affiliate-Compliance
- ✅ `#Werbung` Hashtag in Posts
- ✅ Affiliate-Links klar gekennzeichnet
- ✅ Datenschutz-konforme Speicherung

### Rate Limits
- Facebook: 200 Posts/Stunde pro Page
- OpenAI: Abhängig von Plan
- n8n: Keine Limits bei Self-hosted

## 🐛 Troubleshooting

### Häufige Facebook Graph API Fehler

| Error Code | Beschreibung | Lösung |
|------------|--------------|---------|
| 200 | Permissions error | Page Access Token prüfen |
| 190 | Invalid OAuth token | Token erneuern |
| 10 | Permission denied | Page-Berechtigungen prüfen |
| 100 | Invalid parameter | Payload-Format prüfen |

### Token-Probleme
```bash
# Token-Validierung
curl -X GET "https://graph.facebook.com/v21.0/me?access_token=YOUR_TOKEN"

# Token-Info
curl -X GET "https://graph.facebook.com/v21.0/oauth/access_token_info?access_token=YOUR_TOKEN"
```

### n8n-spezifische Probleme
- **Data Store leer**: Prüfe Collection-Name und Key-Field
- **Execution Timeout**: Erhöhe Timeout in Settings
- **Memory Issues**: Reduziere Batch-Size bei großen Datensätzen

### Debug-Modus
Aktiviere Debug-Logging in n8n:
```bash
N8N_LOG_LEVEL=debug
```

## 📊 Monitoring & Analytics

### Execution Logs
- Erfolgreiche Posts: `Log_Success` Node
- Fehlerhafte Posts: `Log_Fail` Node
- Keine Produkte: `Log_NoProduct` Node

### Facebook Insights
- Post-Reichweite über Graph API abrufen
- Engagement-Metriken für Post-Optimierung

### Optional: Slack/Telegram Integration
Uncomment in `Log_Fail` Node:
```javascript
const webhookUrl = 'https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK';
const slackPayload = {
  text: `Facebook Post fehlgeschlagen: ${error.message}`,
  channel: '#alerts'
};
await $http.request({ method: 'POST', url: webhookUrl, data: slackPayload });
```

## 📝 Lizenz

MIT License - Siehe LICENSE Datei für Details.

## 🤝 Support

Bei Fragen oder Problemen:
1. Prüfe Troubleshooting-Sektion
2. Schaue in n8n Execution Logs
3. Teste einzelne Nodes manuell
4. Erstelle Issue im Repository

---

**Hinweis**: Dieses Tool ist für Bildungs- und Entwicklungszwecke gedacht. Stelle sicher, dass alle Affiliate-Posts den geltenden Gesetzen und Plattform-Richtlinien entsprechen.
