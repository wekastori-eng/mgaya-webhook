// server.js — Meta WhatsApp Webhook kwa Mgaya Online AI
// 1. Sakinisha: npm install express
// 2. Weka environment variables kwenye seva yako (Render, Railway, Cloud Run, n.k.):
//    WHATSAPP_VERIFY_TOKEN=token_yako_ya_siri
//    WHATSAPP_PHONE_NUMBER_ID=phone_number_id_kutoka_meta
//    WHATSAPP_ACCESS_TOKEN=permanent_access_token_kutoka_meta
//    GEMINI_API_KEY=api_key_yako_ya_gemini
// 3. Washa: node server.js
// 4. Bandika https://<seva-yako>/api/whatsapp-webhook kwenye Meta & kwenye app hii.

import express from "express";

const app = express();
app.use(express.json());

const VERIFY_TOKEN = process.env.WHATSAPP_VERIFY_TOKEN || "";
const PHONE_NUMBER_ID = process.env.WHATSAPP_PHONE_NUMBER_ID || "";
const ACCESS_TOKEN = process.env.WHATSAPP_ACCESS_TOKEN || "";
const GEMINI_API_KEY = process.env.GEMINI_API_KEY || "";

// GET: Uthibitisho wa Meta (Webhook Handshake)
app.get("/api/whatsapp-webhook", (req, res) => {
  const mode = req.query["hub.mode"];
  const token = req.query["hub.verify_token"];
  const challenge = req.query["hub.challenge"];

  if (mode === "subscribe" && VERIFY_TOKEN && token === VERIFY_TOKEN) {
    return res.status(200).send(String(challenge || ""));
  }
  return res.sendStatus(403);
});

// POST: Kupokea ujumbe wa mwanafunzi na kujibu kupitia AI + Meta Graph API
app.post("/api/whatsapp-webhook", async (req, res) => {
  // Mjibu Meta 200 haraka ili isirudie kutuma ujumbe huohuo
  res.sendStatus(200);

  try {
    const entry = req.body?.entry?.[0];
    const change = entry?.changes?.[0]?.value;
    const message = change?.messages?.[0];
    if (!message || message.type !== "text") return;

    const studentPhone = String(message.from || "").trim();
    const studentText = String(message.text?.body || "").trim();
    if (!studentPhone || !studentText) return;

    const aiReply = await askTutorAi(studentText);
    if (aiReply) {
      await sendWhatsAppText(studentPhone, aiReply);
    }
  } catch (err) {
    console.error("Webhook error:", err);
  }
});

async function askTutorAi(userText) {
  if (!GEMINI_API_KEY) {
    return "Samahani, GEMINI_API_KEY haijawekwa kwenye seva.";
  }
  const url =
    "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=" +
    encodeURIComponent(GEMINI_API_KEY);

  const response = await fetch(url, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      systemInstruction: {
        parts: [
          {
            text: "Wewe ni Mgaya Online AI, mwalimu wa WhatsApp anayefundisha Kiingereza na kusoma/kuandika Kiswahili. Jibu kwa ufupi, kwa upole, na weka zoezi dogo la A-D ikiwezekana."
          }
        ]
      },
      contents: [{ role: "user", parts: [{ text: userText }] }]
    })
  });

  if (!response.ok) {
    console.error("Gemini API error:", response.status);
    return "";
  }
  const data = await response.json();
  return data?.candidates?.[0]?.content?.parts?.[0]?.text || "";
}

async function sendWhatsAppText(to, body) {
  if (!PHONE_NUMBER_ID || !ACCESS_TOKEN) {
    console.error("Missing WHATSAPP_PHONE_NUMBER_ID or WHATSAPP_ACCESS_TOKEN");
    return;
  }
  const url = "https://graph.facebook.com/v21.0/" + PHONE_NUMBER_ID + "/messages";
  const response = await fetch(url, {
    method: "POST",
    headers: {
      Authorization: "Bearer " + ACCESS_TOKEN,
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      messaging_product: "whatsapp",
      to,
      type: "text",
      text: { body }
    })
  });
  if (!response.ok) {
    console.error("Meta Graph API error:", response.status, await response.text());
  }
}

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log("Webhook inasikiliza kwenye port " + PORT));
