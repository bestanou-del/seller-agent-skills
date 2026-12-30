# Example prompts

Copy, adapt, and paste these into your agent (Claude Code, Codex, or any AI chat). Replace the bracketed parts with your own details. The matching skill loads automatically when skills are installed; otherwise, paste the skill's `SKILL.md` first, then the prompt.

## scrape-to-excel

**English**
> Scrape this public catalog [URL] into an Excel file. One row per product: title, price, category, product link, and links to all images. First show me a sample of the first page so we can check the fields, then run the full catalog until the last page. Save it as `catalog.xlsx` and tell me the exact counts and any products with missing fields.

**Français**
> Extrais ce catalogue public [URL] dans un fichier Excel. Une ligne par produit : titre, prix, catégorie, lien du produit et liens de toutes les images. Montre-moi d'abord un échantillon de la première page pour vérifier les champs, puis lance le catalogue complet jusqu'à la dernière page. Enregistre-le sous `catalogue.xlsx` et donne-moi les nombres exacts et les produits avec des champs manquants.

**العربية**
> اجمع لي هذا الكتالوج العام [الرابط] في ملف Excel. سطر واحد لكل منتج: العنوان، الثمن، الصنف، رابط المنتج، وروابط جميع الصور. أرني أولا عينة من الصفحة الأولى لنتحقق من الحقول، ثم أكمل الكتالوج كاملا حتى آخر صفحة. احفظه باسم `catalog.xlsx` وأخبرني بالأعداد الدقيقة وأي منتجات ناقصة الحقول.

## competitor-review-mining

**English**
> Mine the public reviews of these three competitor listings [links]. Focus on 1–3 star reviews. Group the complaints into themes with counts and one short anonymous example each, then give me a ranked fix list for my product [describe your product and price]. End with three listing sentences that honestly answer the top complaints. Tell me how many reviews you actually read.

**Français**
> Analyse les avis publics de ces trois produits concurrents [liens]. Concentre-toi sur les avis de 1 à 3 étoiles. Regroupe les plaintes par thème avec le nombre de mentions et un court exemple anonyme pour chacun, puis donne-moi une liste d'améliorations classée pour mon produit [décris ton produit et son prix]. Termine par trois phrases pour ma fiche produit qui répondent honnêtement aux plaintes principales. Dis-moi combien d'avis tu as réellement lus.

**العربية**
> حلل التقييمات العامة لهذه المنتجات المنافسة الثلاثة [الروابط]. ركز على تقييمات نجمة إلى ثلاث نجوم. اجمع الشكاوى في مواضيع مع عدد المرات ومثال قصير مجهول لكل موضوع، ثم أعطني قائمة تحسينات مرتبة لمنتجي [صف منتجك وثمنه]. واختم بثلاث جمل لصفحة المنتج تجيب بصدق على أهم الشكاوى. وأخبرني بعدد التقييمات التي قرأتها فعلا.

## etsy-listing-seo

**English**
> Rewrite my Etsy listing for maximum search visibility. Product: [what it is, who it's for, format, what's included, sizes/pages]. Target market: [country/language]. Current title/tags: [paste]. Give me a front-loaded title with character count, 13 tags each within 20 characters, a full description with FAQ, and a photo order plan. Do not invent any material, size, or delivery time I didn't give you — mark unknowns as [TO CONFIRM]. Show me the exact text and wait for my approval before changing anything.

**Français**
> Réécris ma fiche Etsy pour une visibilité maximale dans la recherche. Produit : [ce que c'est, pour qui, format, contenu inclus, tailles/pages]. Marché visé : [pays/langue]. Titre/tags actuels : [colle-les]. Donne-moi un titre optimisé avec le nombre de caractères, 13 tags de 20 caractères maximum chacun, une description complète avec FAQ, et un ordre de photos. N'invente aucun matériau, taille ou délai que je ne t'ai pas donné — marque les inconnues [À CONFIRMER]. Montre-moi le texte exact et attends mon approbation avant de modifier quoi que ce soit.

**العربية**
> أعد كتابة صفحة منتجي على Etsy لأقصى ظهور في البحث. المنتج: [ما هو، لمن هو، الصيغة، ما يتضمنه، المقاسات/عدد الصفحات]. السوق المستهدف: [البلد/اللغة]. العنوان والوسوم الحالية: [الصقها]. أعطني عنوانا محسنا مع عدد الحروف، و13 وسما لا يتجاوز كل واحد 20 حرفا، ووصفا كاملا مع أسئلة شائعة، وترتيبا للصور. لا تخترع أي خامة أو مقاس أو مدة توصيل لم أعطها لك — ضع علامة [للتأكيد] على المجهول. أرني النص الدقيق وانتظر موافقتي قبل تغيير أي شيء.

## pinterest-pin-planner

**English**
> Plan 14 Pinterest pins for the next 7 days, 2 per day. Audience: [countries/languages]. Products to promote: [links]. Free resources I can offer: [links or "help me create one"]. Mix seasonal hooks for [upcoming season/event] with evergreen free-value pins. For each pin give me: date/time with timezone, search phrase, image concept, title, description, board, and link. Show me the full table and wait for my approval before scheduling anything.

**Français**
> Planifie 14 épingles Pinterest pour les 7 prochains jours, 2 par jour. Audience : [pays/langues]. Produits à promouvoir : [liens]. Ressources gratuites que je peux offrir : [liens ou « aide-moi à en créer une »]. Mélange des idées saisonnières pour [saison/événement à venir] avec des épingles gratuites intemporelles. Pour chaque épingle, donne-moi : date/heure avec fuseau horaire, phrase de recherche, concept d'image, titre, description, tableau et lien. Montre-moi le tableau complet et attends mon approbation avant de programmer quoi que ce soit.

**العربية**
> خطط لي 14 منشورا على Pinterest للأيام السبعة القادمة، منشوران في اليوم. الجمهور: [البلدان/اللغات]. المنتجات المراد ترويجها: [الروابط]. موارد مجانية يمكنني تقديمها: [الروابط أو «ساعدني في إنشاء واحد»]. امزج أفكارا موسمية لـ[الموسم/المناسبة القادمة] مع منشورات مجانية دائمة. لكل منشور أعطني: التاريخ والوقت مع المنطقة الزمنية، عبارة البحث، فكرة الصورة، العنوان، الوصف، اللوحة، والرابط. أرني الجدول كاملا وانتظر موافقتي قبل جدولة أي شيء.
