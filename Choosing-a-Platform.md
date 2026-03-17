# Choosing an AI Platform

VA Claim Scout works on any AI platform capable of reading uploaded documents and following detailed instructions. The platforms listed here are the most widely used and easiest to get started with — but they are not the only options.

**The short answer:** if you already use an AI platform and are comfortable with it, try that first. The framework will work on most modern AI tools.

---

## Any Capable AI Will Work

VA Claim Scout is a plain text file — a set of instructions that tells the AI how to analyze your records. Any AI that can read uploaded files and follow detailed instructions can run it.

This includes AI tools not listed here. It includes newer platforms that did not exist when this was written. It even includes AI models you run locally on your own computer — which means your records never leave your device at all.

If you are using a platform not listed here, try it. Type `"Claim Scout, help."` after uploading your files and see how it responds. If it understands and follows the framework, you are good to go.

---

## Recommended Platforms

### Claude (claude.ai) — Recommended

Claude is the recommended platform for VA Claim Scout. It handles very long documents well, produces careful and nuanced analysis, and is particularly strong at medical and legal language.

- **Cost:** Free tier available · Pro plan $20/month
- **Free tier limits:** Message limits apply — sufficient for most analysis sessions
- **Best for:** Deep analysis, long VA Blue Button reports, detailed reports
- **Website:** https://claude.ai

### ChatGPT (chatgpt.com)

ChatGPT is the most widely recognized AI tool and a strong option for running VA Claim Scout. Most veterans have heard of it even if they have not used it.

- **Cost:** Free tier available · Plus plan $20/month
- **Free tier limits:** The free tier uses an older model — Plus gives access to GPT-4o which performs significantly better
- **Best for:** Veterans who are already familiar with ChatGPT
- **Website:** https://chatgpt.com

### Google NotebookLM (notebooklm.google.com)

NotebookLM is completely free and takes a different approach — it keeps its responses tightly grounded in your uploaded documents, which means it is less likely to add information that is not in your records.

- **Cost:** Completely free
- **Requirements:** Google account required
- **Note:** Also upload `VA_Claim_Scout_v0.3.md` as a source alongside your records
- **Best for:** Veterans who prefer Google products or want a completely free option
- **Website:** https://notebooklm.google.com

### Google Gemini (gemini.google.com)

Gemini has one of the largest context windows available — meaning it can process very large documents in a single session. A good option if your Blue Button report is exceptionally long.

- **Cost:** Free tier available · Advanced plan $20/month
- **Best for:** Very large document sets, veterans already using Google One
- **Website:** https://gemini.google.com

---

## Other Options

### Microsoft Copilot (copilot.microsoft.com)

Copilot is built into Windows and Microsoft 365, so many veterans already have access to it. It works with VA Claim Scout but is less consistent on complex medical and legal analysis than the platforms above.

- **Cost:** Free with Windows · Pro $20/month
- **Note:** Results may vary — works better with the Pro version

### Locally Installed AI Models

If privacy is your top priority, you can run an AI model entirely on your own computer. This means your VA records never leave your device — they are never uploaded to any server anywhere.

Options include **Ollama** with models like **Llama 3**, **Mistral**, or **Phi-3**. These are free and run offline. The tradeoff is that locally run models are generally less capable than the cloud-based options above, and setup requires some technical comfort.

If you are interested in this option and want guidance, ask VA Claim Scout — or open a discussion on the GitHub page.

### Other AI Platforms

New AI platforms are launched regularly. If you are using one not listed here — Perplexity, Meta AI, DeepSeek, or any other — you are welcome to try it. Results will vary. The framework performs best on platforms with strong document analysis and long context windows.

---

## A Note on Privacy

All of the cloud-based platforms above have privacy settings. Look for options to turn off data sharing or model training in your account settings.

- **Claude:** claude.ai → Settings → Privacy
- **ChatGPT:** chatgpt.com → Settings → Data Controls → Improve the model for everyone (turn off)
- **NotebookLM and Gemini:** Review Google's AI data settings at myaccount.google.com

VA Claim Scout itself never sees your files. Your records go directly to whichever platform you choose.

---

## Bottom Line

If you are not sure which to use, start with **Claude**. If you already use **ChatGPT**, use that. If you want completely free with no account, use **NotebookLM**. If you want your records to never leave your computer, look into a locally installed model.

Any of these will work. The framework does the heavy lifting — the platform is just the engine.

---

*NOT legal, medical, or official VA advice. Always consult a VSO or VA-accredited attorney before filing.*
*VA Help Line: 1-800-827-1000 (TTY: 711) · Veterans Crisis Line: Call or text 988 (24/7)*
