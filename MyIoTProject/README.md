# 📱 Smart Home IoT — React Native + MQTT

Projeto desenvolvido com base no Guia de Estudo Dirigido da Etec Bento Quirino.

---

## 🚀 Como rodar o projeto

### 1. Instalar dependências
```bash
npm install
```

### 2. Configurar suas credenciais do HiveMQ
Abra o arquivo `.env` e substitua pelos seus dados reais:
```
MQTT_HOST=SEU_CLUSTER.s1.eu.hivemq.cloud
MQTT_PORT=8884
MQTT_PATH=/mqtt
MQTT_USER=seu_usuario
MQTT_PASS=sua_senha
```

### 3. Iniciar o projeto
```bash
npx expo start
```

### 4. Abrir no celular
- Instale o app **Expo Go** no celular
- Escaneie o QR Code que aparecer no terminal

---

## 📁 Estrutura do projeto

```
MyIoTProject/
├── src/
│   ├── services/
│   │   └── mqttService.js      ← Lógica do protocolo MQTT
│   └── components/
│       ├── StatusModal.js      ← Modal de erro de conexão
│       ├── LightControl.js     ← Botão de controle do LED
│       └── Gauges.js           ← Medidores de temperatura e umidade
├── .env                        ← Suas credenciais (NÃO enviar ao GitHub)
├── .env.example                ← Modelo das variáveis de ambiente
├── .gitignore
├── App.js                      ← Tela principal
├── app.json
├── babel.config.js
└── package.json
```

---

## 🔌 Tópicos MQTT utilizados

| Tópico      | Direção         | Descrição               |
|-------------|-----------------|-------------------------|
| `casa/luz`  | App → ESP32     | Liga/desliga o LED (1/0)|
| `casa/temp` | ESP32 → App     | Temperatura em °C       |
| `casa/umid` | ESP32 → App     | Umidade em %            |

---

## ⚠️ Observações

- O arquivo `.env` **nunca** deve ser enviado ao GitHub
- Para conexões seguras via WebSocket no React Native, use a porta **8884**
- Use `parseFloat()` nos valores de temperatura e umidade recebidos via MQTT
