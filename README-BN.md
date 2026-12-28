# RS AI — Public + Personal split starter

দুটি আলাদা deployment folder:
- `PUBLIC-RS-AI/` — public user-facing copy
- `PERSONAL-RS-AI/` — owner-only development copy

এগুলো একই ZIP থেকে আলাদা কপি; এখনই complete independent production systems নয়। Personal copy-তে owner authentication, persistent private DB এবং safe code-update pipeline যোগ করা বাকি। Public copy-তে premium/payment server-side security audit বাকি।

**নিরাপত্তা:** মূল ZIP-এ থাকা `DEBUG_KEYSTORE.txt` এবং nested `RS_AI_Project_v2.zip` এই package থেকে বাদ দেওয়া হয়েছে। পুরোনো Git history-তে এগুলো commit হয়ে থাকলে repository-তে private থাকা যথেষ্ট নয়—keystore rotate/replace করতে হবে এবং Git history থেকে secret purge করতে হবে।
