VALDR - SEO PACK (19 December 2026)
====================================

1) WHAT TO UPLOAD
Put all of these in the ROOT of the repo (same folder as index.html), then commit:

   index.html            replaces the current one
   robots.txt            new
   sitemap.xml           new
   favicon.ico           new
   apple-touch-icon.png  new
   og-image.png          new
   logo.png              new

Leave CNAME exactly as it is. GitHub Pages publishes about a minute after the commit.

You can drag all of them at once into the repo page ("Add file" > "Upload files").
Uploading index.html the same way overwrites the old one.


2) WHAT CHANGED IN index.html
Only the <head> block, plus two image alt attributes:

   - title tag: now says what the studio actually does
   - meta description: rewritten
   - canonical URL: https://valdr.agency/
   - robots meta: index, follow, large image previews allowed
   - Open Graph + Twitter card tags, using og-image.png (1200x630)
   - JSON-LD structured data: Organization (name, URL, logo, email, the five
     services, target countries) + WebSite + WebPage
   - favicon and apple-touch-icon links
   - header logo alt now describes the studio; the loading-screen logo is marked
     decorative (alt="")

Nothing else: no CSS, no JavaScript, no visible copy, no layout, no animation.
Proof: exactly 4 lines of the file changed (the old title + description, the two
image lines). Everything else in the diff is new tags added inside <head>.


3) CHECKS AFTER UPLOAD (2 minutes)
   - https://valdr.agency/robots.txt and https://valdr.agency/sitemap.xml both open.
   - Paste https://valdr.agency into a link preview tester (opengraph.xyz or the
     Facebook sharing debugger): you should see the black card with the cyan logo.
   - Open the site on your phone: it must look exactly like before. If anything
     looks off, tell me and I will fix it.


4) TWO THINGS ONLY YOU CAN DO (GitHub and DNS, not files)
   a) GitHub > repo > Settings > Pages > tick "Enforce HTTPS".
      Right now http://valdr.agency still loads over plain HTTP. That is a second
      copy of the page and no forced encryption.

   b) www.valdr.agency is broken: the certificate does not cover "www", so anyone
      who types www.valdr.agency gets a browser security warning.
      Fix: in the Hostinger DNS panel add one record
          Type: CNAME   Name: www   Value: engahmedtarek2024-lang.github.io
      Leave the existing A records for the bare domain alone. GitHub then issues
      a certificate that covers www too, and www redirects to valdr.agency.


5) WHAT THIS CAN AND CANNOT DO (honest version)
   Can: get the site indexed correctly, give Google a clean result (title,
   description, favicon), make links shared on WhatsApp / Slack / LinkedIn /
   X show the right card, and remove the small technical things that hold a new
   site back.

   Brand name: ranking first for "VALDR" or "VALDR agency" is realistic once
   Google indexes the site, usually a few weeks.

   Category searches: ranking for "AI video production agency", "AI ads studio"
   and similar is NOT realistic from meta tags alone. Those need text content
   (a page per service, case studies), links from other websites, and time. A
   single page with about 3,700 characters of text will not get there, no matter
   how good the tags are.


6) NEXT STEPS (not done, your call)
   - Google Search Console: add valdr.agency as a property, verify it (it gives
     you a DNS record or an HTML tag - paste it to me and I add it), then submit
     sitemap.xml. That is how you see the searches people type before they click.
   - Real text: one page per service and one page per campaign. That is the
     actual ranking lever, not tags.


7) ONE THING TO CONFIRM
   The site lists four addresses: sales@, ahmed@, hello@ and ceo@. Only one
   mailbox exists, so three of them probably bounce. Tell me which one is live
   and I will point the structured data at that one only.


------------------------------------------------------------
بالعربي - نفس الكلام باختصار
------------------------------------------------------------

الملفات اللي هترفعها: كل الملفات اللي في الفولدر ده، في نفس مكان index.html
في الريبو. سيبت CNAME زي ما هو. ارفعهم كلهم مرة واحدة من زرار Add file.

اللي اتغير في index.html: الـ head بس، وصفين alt للصور. مفيش أي تغيير في
التصميم ولا الكوبي ولا الأنيميشن. اللي اتضاف: عنوان الصفحة، الوصف اللي بيظهر
في جوجل، اللينك الأساسي، تاجز المشاركة (أول ما حد يبعت اللينك على واتساب أو
سلاك أو لينكدإن هيظهر كارت أسود فيه اللوجو)، بيانات منظمة بتقول لجوجل اسم
الشركة والخدمات والدول، وأيقونة التاب.

بعد الرفع: افتح valdr.agency/robots.txt و valdr.agency/sitemap.xml، لازم
الاتنين يفتحوا. وافتح الموقع من الموبايل، لازم يبقى زي ما هو بالظبط.

حاجتين انت بس اللي تعملهم:
1. من Settings في الريبو، صفحة Pages، علّم على Enforce HTTPS. دلوقتي
   http://valdr.agency بيفتح من غير تشفير.
2. www.valdr.agency مكسور: الشهادة مش مغطية www، فأي حد بيكتب www بياخد
   تحذير أمان من المتصفح. الحل: في DNS بتاع هوستنجر ضيف سجل CNAME اسمه www
   وقيمته engahmedtarek2024-lang.github.io، وسيب سجلات A بتاعة الدومين زي
   ما هي. جيتهاب هيطلع شهادة بتغطي www كمان.

النتيجة المتوقعة بصراحة: اسم VALDR نفسه، ترتيب أول في جوجل عليه واقعي بعد
ما جوجل يفهرس الموقع. إنما كلمات زي "AI video production agency" مش هتترتب
عليها بالتاجز لوحدها، دي محتاجة كلام حقيقي على الموقع (صفحة لكل خدمة، صفحات
شغل) ولينكات من مواقع تانية ووقت. الصفحة الواحدة اللي فيها حوالي 3,700 حرف
مش هتوصل لكده.

الخطوة الجاية لما تحب: Google Search Console، نضيف الدومين ونتأكد منه (ابعتلي
الكود اللي هيديهولك وأنا أحطه)، ونبعت الـ sitemap. وكمان صفحات نص حقيقية لكل
خدمة. ده اللي بيجيب الترتيب فعلاً.

آخر حاجة: الموقع فيه أربع إيميلات (sales و ahmed و hello و ceo). في بوكس واحد
بس شغال، يعني تلاتة منهم بيرجعوا إيرور. قولي أنهي واحد الشغال وأنا أظبط
البيانات المنظمة عليه.
