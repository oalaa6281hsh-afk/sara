<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>إنشاء موقع إلكتروني بالذكاء الاصطناعي - الصف الثاني الإعدادي</title>
    <!-- استدعاء خط عربي احترافي من جوجل -->
    <link href="https://googleapis.com" rel="stylesheet">
    <style>
        :root {
            --primary: #2563eb;
            --secondary: #1e40af;
            --accent: #06b6d4;
            --bg-light: #f8fafc;
            --text-dark: #1e293b;
            --text-muted: #64748b;
            --white: #ffffff;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Cairo', sans-serif;
            background-color: var(--bg-light);
            color: var(--text-dark);
            line-height: 1.8;
        }

        /* شريط الترويسة العلوي */
        .top-banner {
            background: linear-gradient(135deg, var(--secondary), var(--primary), var(--accent));
            color: var(--white);
            padding: 40px 20px;
            text-align: center;
            border-bottom-left-radius: 30px;
            border-bottom-right-radius: 30px;
            box-shadow: 0 10px 25px rgba(37, 99, 235, 0.2);
        }

        .badge {
            display: inline-block;
            background-color: rgba(255, 255, 255, 0.2);
            padding: 6px 18px;
            border-radius: 50px;
            font-size: 0.95rem;
            font-weight: 700;
            margin-bottom: 15px;
            backdrop-filter: blur(5px);
        }

        .top-banner h1 {
            font-size: 2.3rem;
            font-weight: 800;
            margin-bottom: 15px;
        }

        /* بطاقة الإشراف والإعداد */
        .credits-box {
            background-color: var(--white);
            color: var(--text-dark);
            max-width: 650px;
            margin: 20px auto 0;
            padding: 15px 25px;
            border-radius: 15px;
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            gap: 15px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            font-weight: 700;
            font-size: 1.1rem;
        }

        .credits-box span {
            color: var(--primary);
        }

        /* حاوية المحتوى الرئيسية */
        .container {
            max-width: 1000px;
            margin: 40px auto;
            padding: 0 20px;
        }

        .intro-card {
            background: var(--white);
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
            margin-bottom: 35px;
            border-right: 6px solid var(--primary);
        }

        .intro-card h2 {
            color: var(--primary);
            margin-bottom: 10px;
            font-size: 1.6rem;
        }

        /* شبكة الخطوات والصور */
        .steps-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(420px, 1fr));
            gap: 25px;
            margin-bottom: 40px;
        }

        .step-card {
            background: var(--white);
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 6px 20px rgba(0, 0, 0, 0.06);
            transition: transform 0.3s ease;
            display: flex;
            flex-direction: column;
        }

        .step-card:hover {
            transform: translateY(-5px);
        }

        .step-card img {
            width: 100%;
            height: 220px;
            object-fit: cover;
            border-bottom: 3px solid var(--accent);
        }

        .step-content {
            padding: 25px;
            flex-grow: 1;
        }

        .step-number {
            background-color: var(--primary);
            color: var(--white);
            width: 35px;
            height: 35px;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            border-radius: 50%;
            font-weight: 800;
            margin-left: 10px;
        }

        .step-content h3 {
            display: inline-block;
            color: var(--secondary);
            font-size: 1.3rem;
            margin-bottom: 12px;
        }

        .step-content p {
            color: var(--text-muted);
            font-size: 1rem;
        }

        /* قسم الخلاصة */
        .summary-box {
            background: linear-gradient(to left, #eff6ff, #dbeafe);
            border: 2px dashed var(--primary);
            border-radius: 20px;
            padding: 25px;
            text-align: center;
        }

        .summary-box h3 {
            color: var(--secondary);
            margin-bottom: 10px;
        }

        footer {
            text-align: center;
            padding: 25px;
            background-color: var(--text-dark);
            color: var(--white);
            margin-top: 50px;
            font-size: 0.95rem;
        }

        @media (max-width: 600px) {
            .steps-grid {
                grid-template-columns: 1fr;
            }
            .top-banner h1 {
                font-size: 1.7rem;
            }
        }
    </style>
</head>
<body>

    <!-- بداية رأس الصفحة -->
    <header class="top-banner">
        <div class="badge">مادة الكمبيوتر وتكنولوجيا المعلومات - الصف الثاني الإعدادي</div>
        <h1>إنشاء موقع إلكتروني بمساعدة الذكاء الاصطناعي (AI)</h1>
        
        <!-- مربع الأسماء المطلوب في أول الدرس -->
        <div class="credits-box">
            <div>إشراف المعلمة: <span>ميس سارة</span></div>
            <div>إعداد الطالب: <span>عدي علاء</span></div>
        </div>
    </header>

    <!-- المحتوى الرئيسي للدرس -->
    <main class="container">

        <!-- مقدمة الدرس -->
        <section class="intro-card">
            <h2>مقدمة الدرس: كيف غيّر الذكاء الاصطناعي تصميم المواقع؟</h2>
            <p>
                في السابق، كان إنشاء موقع إلكتروني يتطلب كتابة مئات الأسطر من الأكواد البرمجية مثل <strong>HTML</strong> و <strong>CSS</strong> و <strong>JavaScript</strong>. أما اليوم، وبفضل أدوات الذكاء الاصطناعي، أصبح بإمكان أي طالب تصميم موقع إلكتروني متكامل في دقائق معدودة عن طريق كتابة الأوامر النصية (Prompts) فقط!
            </p>
        </section>

        <!-- خطوات الإنشاء مدعومة بـ 4 صور -->
        <section class="steps-grid">
            
            <!-- البطاقة والصورة 1 -->
            <article class="step-card">
                <img src="https://unsplash.com" alt="التخطيط وكتابة الأوامر للذكاء الاصطناعي">
                <div class="step-content">
                    <span class="step-number">1</span>
                    <h3>تحديد فكرة الموقع وكتابة الأمر</h3>
                    <p>
                        نبدأ بتحديد هدف الموقع (موقع تعليمي، مدونة، أو متجر)، ثم نكتب وصفاً واضحاً لأداة الذكاء الاصطناعي يوضح الألوان والأقسام التي نريدها في الصفحة.
                    </p>
                </div>
            </article>

            <!-- البطاقة والصورة 2 -->
            <article class="step-card">
                <img src="https://unsplash.com" alt="توليد الأكواد البرمجية تلقائيا">
                <div class="step-content">
                    <span class="step-number">2</span>
                    <h3>توليد التصميم والأكواد تلقائياً</h3>
                    <p>
                        يقوم الذكاء الاصطناعي بتحليل طلبك وبناء الهيكل الأساسي للموقع وتوليد أكواد HTML وتنسيقات CSS بشكل فوري ودقيق دون أخطاء برمجية.
                    </p>
                </div>
            </article>

            <!-- البطاقة والصورة 3 -->
            <article class="step-card">
                <img src="https://unsplash.com" alt="تعديل النصوص والصور في الموقع">
                <div class="step-content">
                    <span class="step-number">3</span>
                    <h3>تعديل المحتوى وإضافة الصور</h3>
                    <p>
                        بعد ظهور التصميم الأولي، نقوم بمراجعة النصوص العربية، وتغيير الصور والخطوط لتناسب ذوقنا، والتأكد من أن الموقع يعمل بشكل جيد على الهاتف والكمبيوتر.
                    </p>
                </div>
            </article>

            <!-- البطاقة والصورة 4 -->
            <article class="step-card">
                <img src="https://unsplash.com" alt="نشر الموقع على شبكة الإنترنت">
                <div class="step-content">
                    <span class="step-number">4</span>
                    <h3>حفظ ونشر الموقع على الإنترنت</h3>
                    <p>
                        في الخطوة الأخيرة، نحفظ الملف بصيغة <code>index.html</code> ونرفعه على إحدى منصات الاستضافة المجانية ليصبح متاحاً لجميع الزوار حول العالم.
                    </p>
                </div>
            </article>

        </section>

        <!-- خلاصة الدرس -->
        <section class="summary-box">
            <h3>💡 تذكر يا بطل ثانية إعدادي!</h3>
            <p>
                الذكاء الاصطناعي أداة مساعدة ذكية توفر الوقت والجهد، لكن فهمك لأساسيات لغة <strong>HTML</strong> يجعلك قادراً على تعديل وتطوير أي موقع باحترافية.
            </p>
        </section>

    </main>

    <!-- تذييل الصفحة -->
    <footer>
        <p>مشروع مادة الكمبيوتر وتكنولوجيا المعلومات - الصف الثاني الإعدادي | إعداد: عدي علاء - إشراف: ميس سارة</p>
    </footer>

</body>
</html>
