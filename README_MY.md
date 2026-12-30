# ရော်ဖြန်း 3D Live AI Voice World — Free Deployment Guide

ဒီဖိုင်တွဲဟာ ဇာတ်ကောင် ၁၁ ဦးလုံးက **စာသားအသစ်တွေ ကိုယ့်ဘာသာစဉ်းစားပြီး တကယ့်အသံနဲ့ တိုက်ရိုက်ပြန်ပြော** နိုင်အောင် ပြင်ဆင်ထားတဲ့ Vercel Project ဖြစ်ပါတယ်။

## ပါဝင်သောဖိုင်များ
- `index.html` — 3D ရော်ဖြန်း Open World (ဇာတ်ကောင် ၁၁ ဦး + ရွာသား ၂၆ ဦး + မြို့ကြီးများ + PS2 ခလုတ် + ကား/လေယာဉ်)
- `api/chat.js` — Vercel Serverless Function (Gemini API + TTS Voice)
- `vercel.json` & `package.json` — Vercel configuration

## အခမဲ့ (Free) တင်နည်း အဆင့်ဆင့်

### အဆင့် ၁ — Free API Key ယူရန်
1. [Google AI Studio](https://aistudio.google.com/) သို့ ကိုယ့် Gmail ဖြင့် ဝင်ပါ။
2. **Get API Key → Create API Key** နှိပ်ပြီး ရလာသော key ကို ကူးယူထားပါ။ (ဘယ်သူ့ကိုမှ မပြပါနှင့် / HTML ထဲ တိုက်ရိုက်မထည့်ပါနှင့်)

### အဆင့် ၂ — GitHub ပေါ်တင်ရန်
1. GitHub account အခမဲ့ဖွင့်ပြီး Repository အသစ်တစ်ခု ဖန်တီးပါ။
2. ဒီ folder ထဲက ဖိုင်အားလုံး (`index.html`, `api/chat.js`, `vercel.json`, `package.json`) ကို Upload တင်ပါ။

### အဆင့် ၃ — Vercel ပေါ်တင်ပြီး Key ထည့်ရန်
1. [Vercel](https://vercel.com/) တွင် GitHub ဖြင့် Sign in လုပ်ပြီး **Add New Project** မှ ခုနက repo ကို ရွေးပါ။
2. **Environment Variables** နေရာတွင်:
   - Name: `GEMINI_API_KEY`
   - Value: *(အဆင့် ၁ က ကူးယူထားသော API Key)*
3. **Deploy** နှိပ်လိုက်ပါ။

Deploy ပြီးသွားတာနဲ့ ရလာတဲ့ Link ကိုဖွင့်ပြီး ဘယ်ဘက်အောက်ကီးဘုတ်မှာ မြန်မာလိုကြိုက်တာရိုက်ထည့်လိုက်ပါ — အနီးဆုံးဇာတ်ကောင်က သူ့စရိုက်အတိုင်း စာသားအသစ်နဲ့ **တကယ့်အသံထွက်** ပြန်ပြောပါလိမ့်မယ်။
