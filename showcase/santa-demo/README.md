# Tavus Santa Demo  

## Build Your Own Santa  
Welcome to the Tavus Santa Demo, a holiday-themed showcase of [Conversational Video Interface (CVI)](https://docs.tavus.io/sections/conversational-video-interface/cvi-overview) technology. With this demo, you can create interactive, lifelike Santa Personas or use it as a foundation to build your own Conversational AI experiences.  

Start by forking the ready-to-use **Santa Demo** and explore Tavus CVI's real-time video interactions. Whether you need the classic Santa or a customized version, the demo provides all the building blocks to get started.  

<p align="center">
  <img src="./public/images/demo.gif" alt="AI Santa Demo" width="70%">
</p>  

<p align="center">
  <a href="https://stackblitz.com/github/Tavus-Engineering/tavus-examples/tree/main/showcase/santa-demo?file=src%2FApp.tsx" target="_blank">
    <img src="https://developer.stackblitz.com/img/open_in_stackblitz.svg" alt="Fork and Deploy in StackBlitz">
  </a>
</p> 

---

## 🍴 **Forking & Running the Demo**  

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the development server:**
   ```bash
   npm run dev
   ```
3. **OR** You can **fork and deploy** the Santa Demo in seconds with **StackBlitz** and start building your own Santa experience.  

<p align="center">
  <a href="https://stackblitz.com/github/Tavus-Engineering/tavus-examples/tree/main/showcase/santa-demo?file=src%2FApp.tsx" target="_blank">
    <img src="https://developer.stackblitz.com/img/open_in_stackblitz.svg" alt="Fork and Deploy in StackBlitz">
  </a>
</p>  

---

## 🎨 **Customize Your Santa**  
Modify Santa's personality, visuals, and workflows to create your own version of the man in red. Whether you want **Vacation Santa**, **Cool Santa**, or something completely unique, Tavus Personas make it possible to put your own twist on the holiday favorite.

<br></br>

<p align="center">
  <img src="./public/images/s3.png" alt="Santa Personas Preview" width="45%">
  <img src="./public/images/s4.png" alt="Santa Persona Options" width="45%">
</p>  




**With Tavus Personas, your imagination is the limit! you can explore and modify a variety of Santas:**  
- **Sad Santa**: A melancholy Santa who loves storytelling.  
- **Mad Max Santa**: Apocalypse-ready Santa in a post-holiday world.  
- **Vacation Santa**: Santa in flip-flops and sunglasses on a beach.  
---

## ⚙️ **How It Works**  

**What exactly is a Tavus Persona?**

Tavus now calls a Persona a [PAL (Personified Application Layer)](https://docs.tavus.io/sections/conversational-video-interface/pal/what-is-a-pal). The PAL configures behavior and pipeline layers, while its Face and Voice determine appearance and speech. You can still customize the character for a specific role. For new PALs, follow the [Create PAL API reference](https://docs.tavus.io/api-reference/pals/create-pal), which requires a `default_face_id`. The existing Santa demo uses the legacy `persona_id` request field in [`src/api/createConversation.ts`](./src/api/createConversation.ts); Tavus documents that field as a supported compatibility alias, so you can use your PAL ID there without having to rewrite the demo.

**With Tavus's APIs, you can:**

- **Create a Persona**: Start with Santa or create a completely new character (make sure to include santa's Replica ID: `r3fbe3834a3e` in your new Persona). Create a new Persona [via API](https://docs.tavus.io/api-reference/personas/create-persona) via API or in the [Tavus Platform](https://platform.tavus.io/personas/create).
- **Customize**: Edit your Persona’s greeting, conversation context, and more.  
- **Deploy**: Integrate the demo into any React project for a scalable experience.

**The Santa Demo stack includes:**
- React
- TypeScript
- Vite
- Tailwind CSS
- Framer Motion

---

## 🎨 **Customize Santa (and the conversation)**

Update the `persona_id` in the `createConversation.ts` file to use your new Santa variant or an entirely different character.  

Customize your webhook's setting to change Santa's personality personalize the greeting, adjust the conversation settings, and more! For example, to swap out the Persona, locate the following snippet in `createConversation.ts` and update the Persona ID:

   ```typescript
   body: JSON.stringify({
     // Replace with your own Persona ID
     persona_id: "p5317866", // Santa's unique persona ID in Tavus
     replica_id: "r79e1c033f", // Santa's unique replica ID
     conversation_name: "A Chat with Santa", // Name of the Santa-themed conversation
     conversational_context: "You are about to talk to Santa Claus, the jolly figure of holiday cheer...", // Adds context for the conversation
     custom_greeting: "Ho Ho Ho! Merry Christmas! How can Santa help you today?", // Santa's iconic greeting
     properties: {
       language: "english", // Language for the conversation (30 avalible languages!)
     },
   }),

   ```

---

## 📚 **Learn More About Tavus**  

- [Developer Documentation](https://docs.tavus.io/)  
- [API Reference](https://docs.tavus.io/api-reference/)
- [Tavus Platform](https://platform.tavus.io/)  
- [PAL customization overview](https://docs.tavus.io/sections/conversational-video-interface/pal/overview)
- [Daily React Reference](https://docs.daily.co/reference/daily-react)
