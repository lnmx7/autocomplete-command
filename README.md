# Autocomplete Command (Suggestions While Typing)

> A /lang slash command with a text option that suggests a list which filters as the member types (up to 25 suggestions). The base of any command with a long list such as works, names or products.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/autocomplete-command)

**Language:** JavaScript  
`Discord` `discord.js` `Slash Commands` `Autocomplete` `Options` `Bot` `Code`

## 🚀 Setup
1. Put the code in a `lang.js` file inside the `commands` folder
2. In your `interactionCreate` event, before handling commands, add: `if (i.isAutocomplete()) { const c = i.client.commands.get(i.commandName); return c?.autocomplete?.(i); }` (change `i.client.commands` to wherever you store your commands)
3. Start the bot with the {{Run command}} and try `/lang` then type any letter
4. Change the `LANGS` list or load it from your database

```bash
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. ضع الكود في ملف `lang.js` داخل مجلد `commands`
2. أضف في حدث `interactionCreate` قبل معالجة الأوامر: `if (i.isAutocomplete()) { const c = i.client.commands.get(i.commandName); return c?.autocomplete?.(i); }` (غيّر `i.client.commands` إلى المكان اللي تخزّن فيه أوامرك)
3. شغّل البوت عن طريق {{أمر التشغيل}} وجرّب `/lang` واكتب أي حرف
4. غيّر قائمة `LANGS` أو اجلبها من قاعدة بياناتك

## 💻 Code

See [`lang.js`](lang.js).

## 📝 بالعربي

**كود أمر بإكمال تلقائي (Autocomplete) أثناء الكتابة**

أمر سلاش /lang فيه خيار نصي يقترح على العضو قائمة تتفلتر أثناء الكتابة (حتى 25 اقتراح). أساس أي أمر فيه قائمة طويلة مثل الأعمال أو الأسماء أو المنتجات.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/autocomplete-command/releases)
