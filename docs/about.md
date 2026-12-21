# TEZSOT — Master Product Specification v2.0

> **Status: consolidated canonical specification v2.0 / 22.12.2026.** 24 approved founder decisions (ADR-001–010, ADR-018–031), 7 proposed technical ADRs. 16 modules + 48 approved subcapabilities in commercial MVP; 78 target tools. AI Commerce Platform — One Photo. One Ad. One Link. Requirements, not verified implementation. See §130 and Appendix F.

- [PART I — Product Foundation](#part-1) (1–13)
- [PART II — Market & Business Strategy](#part-2) (14–24)
- [PART III — Platform Architecture](#part-3) (25–33)
- [PART IV — Core Content Platform](#part-4) (34–53)
- [PART V — User Experience](#part-5) (54–67)
- [PART VI — AI Architecture](#part-6) (68–80)
- [PART VII — Technical Architecture](#part-7) (81–99)
- [PART VIII — Internationalization](#part-8) (100–110)
- [PART IX — Business Operations](#part-9) (111–119)
- [PART X — Product Delivery](#part-10) (120–134)
- [Appendix A — Source evidence by topic](#appendix-a)
- [Appendix B — Traceability](#appendix-b)
- [Appendix C — Atomic semantic requirements](#appendix-c)
- [Appendix D — Acceptance and implementation contracts](#appendix-d)
- [Appendix E — Audit and source disposition (historical)](#appendix-e)
- [Appendix F — Consolidation v2.0 / catalog / acceptance / traceability](#appendix-f)

<a id="part-1"></a>

# PART I — Product Foundation

<a id="section-1"></a>

## 001. Document Metadata & Versioning

Версия 2.0 · 22.12.2026 · Каноническая спецификация требований, не подтверждение реализации. Приоритет: последние явные решения основателя и уточнение миссии > прежние решения ADR-001–010 в непротиворечащей части и task.md > 1.md > референсы 2–7.md. 24 решения: ADR-001–010 и ADR-018–031. ADR-011–017 остаются PROPOSED. ADR-001 уточнён, не отменяет Content & UGC как функциональное ядро. CONFIRMED — согласовано, не обязательно реализовано; PLANNED — roadmap; PROPOSED/SHOULD/MAY — предложения; TBD — не решено; CONFLICT; DEPRECATED. MUST — утверждённое требование. Приложение A — неизменённые исходные материалы; E — исторический аудит v1.1. B–D читаются с уточнениями F; прежние superseded положения не действуют. Никакой внешний benchmark не является тарифом, контрактом или SLA TEZSOT. Codex/Claude Code не реализуют TBD как факт.


<a id="section-2"></a>

## 002. Table of Contents

См. индекс разделов в начале документа. Все номера стабильны; ссылки вида §39 обозначают соответствующий раздел, FR/ADR/AC — идентификаторы.

<a id="section-3"></a>

## 003. Executive Summary

PRD-001 MUST: TEZSOT — **AI Commerce Platform (Uzbekistan First)** для малого и среднего бизнеса. AI Business Content & UGC — функциональное ядро. **One Photo. One Ad. One Link.** Фото товара или описание услуги → AI-контент и UGC → продающая ссылка → реклама → CTA → заказ, оплата или бронирование → аналитика. Полный цикл — центральное ценностное предложение, не второстепенная опция продукта. Tool First сохраняет независимый доступ к инструментам. 16 модулей и 48 подфункций коммерческого MVP, 78 инструментов в 8 категориях целевого каталога; 6 клиентских поверхностей, единая глобальная платформа .uz/.com. См. §54, §120, F.


<a id="section-4"></a>

## 004. Product Overview

Два входа: флагманский коммерческий путь и отдельный инструмент. Исходники: фото, ссылка, текст/описание услуги, персонаж, шаблон или сохранённый материал. Контент — двигатель, реклама — доставка предложения аудитории, checkout/booking — конверсия интереса в действие, аналитика — обратная связь. Цель — сократить сложность запуска продаж, не просмотры ради просмотров. Для самостоятельной генерации не обязательны магазин, Brand Kit, проект или ad account. Полный путь требует проверенного предложения, необходимых прав и согласованного бюджета.


<a id="section-5"></a>

## 005. Product Vision

PRD-002 MUST: сделать путь от товара до покупателя проще и короче, снизить барьер регулярного производства качественного контента и продвижения, дать предпринимателю возможность принимать и измерять заказы/бронирования. Global Ready без дублирования продуктов. Скорость — сокращение времени подготовки/числа действий, не гарантия времени до продажи.


<a id="section-6"></a>

## 006. Product Mission

Миссия: сделать цифровые продажи доступными каждому предпринимателю Узбекистана без необходимости становиться фотографом, дизайнером, видеографом, таргетологом или программистом. Объединить создание, проверку, выпуск контента, запуск рекламы и приём заказов в одном сценарии. Не гарантировать продажи.


<a id="section-7"></a>

## 007. Product Philosophy

Tool First + Hybrid Creative Experience (ADR-018): самостоятельные инструменты, общая творческая среда, опциональные проекты, личное пространство. One-Click Generation и Template-Based Production — основной UX; системный выбор модели и подготовка промпта, минимальный обязательный ввод. Не требовать ручного промптинга, выбора провайдера или утверждения каждого производственного этапа. Сохраняются human review, согласия, цена до запуска, контроль внешних действий. Редактирование материала и текстовый вход в соответствующих инструментах сохранены; отдельный advanced mode не утверждён. Natural Human Realism и Strict Anti-AI-Slop — творческие цели QC, не обещание идеальной генерации.


<a id="section-8"></a>

## 008. Problems We Solve

Высокие стоимость/сроки съёмки, нестабильные AI-герои и бренд-стиль, ручной монтаж, отсутствие навыков таргета, разрозненные кабинеты и потерянные заказы, отсутствие checkout/записи, непонятные расходы и конверсии, локализация. Красивое видео само по себе не решает задачу продаж. Доступ к магазину/аккаунту не означает разрешение на публикацию или расход.


<a id="section-9"></a>

## 009. Value Proposition

**One Photo. One Ad. One Link. / Одно фото. Одна реклама. Одна ссылка. / Bitta surat. Bitta reklama. Bitta havola.** Предприниматель загружает фото товара или описание услуги, выбирает шаблон, получает проверяемый креатив и связанную продающую ссылку, утверждает рекламу и бюджет; покупатель нажимает CTA и оформляет заказ/оплату/бронирование. Продавец видит результат в TEZSOT. Слоган не ограничивает число фото, креативов, ссылок или каналов; для услуги фото не обязательно. Переиспользование активов. Не обещать гарантированные продажи, вирусность, сроки, ROAS, доход, одобрение рекламы или отсутствие комиссий.


<a id="section-10"></a>

## 010. Product Positioning

ADR-001 CONFIRMED, уточнён последующим явным решением: рыночная категория **AI Commerce Platform**, Uzbekistan First; AI Business Content & UGC — функциональное ядро и самостоятельный способ работы. Commerce & Ads — обязательная часть утверждённого коммерческого MVP и центральной ценности, не вспомогательная надстройка. Полный путь не навязывается каждому прямому инструменту. Не позиционировать как независимый генератор, ERP, платёжный сервис или обещание автоматических продаж.


<a id="section-11"></a>

## 011. Brand Identity

TEZSOT (tez sot — быстрая продажа); tezsot.uz и tezsot.com. Манифест: AI — технология, продажи — причина выбора продукта. Big Idea: One Photo. One Ad. One Link. Главный слоган: От фотографии до продажи / Suratdan savdogacha. Призыв: Загрузи. Продвигай. Продавай. / Yukla. Reklama qil. Sot. Tone: простой, уверенный, естественный UZ/RU, реальные проблемы бизнеса. Старые слоганы и токены 1.md — reference; Apple Minimalism утверждён, конкретный UI/логотип/токены согласуются после референсов. Юридическое имя и support TBD. Не выдавать demo и логотипы партнёров за работающие интеграции.


<a id="section-12"></a>

## 012. Product Terminology

Tool — отдельная точка входа; Character — повторно используемый образ; Asset — версия медиа; Generation — задача и результат; Product/Service — проверенная позиция каталога; Board — доска вариантов; Campaign — цель и материалы; Publication — размещение по destinations; Credits — единицы потребления, не рекламные деньги.

<a id="section-13"></a>

## 013. Product Ecosystem

Content & UGC → Advertising → Commerce & Checkout → Analytics. Creative Studio, Character/Voice, Brand/Catalog, Templates, Personal Workspace/Media Library, Planner/Publishing, Ads, Commerce, AI Gateway, Billing, MCP, Admin, Trust & Safety. Общие права, активы и учёт. Не три бренда и не 78 независимых приложений.


<a id="part-2"></a>

# PART II — Market & Business Strategy

<a id="section-14"></a>

## 014. Uzbekistan First Strategy

PRD-003 MUST: пилот для SMB Узбекистана, естественные UZ/RU тексты и проверка речи с носителями. Интервью, прямой outreach, Instagram Reels, Telegram, микроавторы, лендинг пилота, реальные демонстрации. Click — кандидат, Meta/Telegram — целевые каналы, не партнёры.

<a id="section-15"></a>

## 015. Global Expansion Strategy

Одна кодовая база, аккаунты, БД и инфраструктура; международный домен и локализация. Добавлять рынки после проверки языка, прав, платежей и API. Центральная Азия — историческое направление, последовательность стран TBD.

<a id="section-16"></a>

## 016. Target Markets

CONFIRMED: Узбекистан первым, затем мировой рынок. Список стран, даты и бюджеты экспансии TBD.

<a id="section-17"></a>

## 017. Target Audience

ADR-002: малый и средний бизнес. Соло-креаторы, агентства и growth-команды — вторичные сценарии из 2–7.md, не равноприоритетный ICP.

<a id="section-18"></a>

## 018. Customer Segments

Магазины/бутики, Instagram/Telegram sellers, производители, домашний бизнес, marketplace/D2C sellers, рестораны, салоны и другие услуги. Первичный пилот 1.md предлагает продавцов с товаром, фото и ценой; расширение на услуги согласовано. Крупные ERP-клиенты не первичный ICP.

<a id="section-19"></a>

## 019. User Personas

PROPOSED: собственник без маркетолога; менеджер каталога; сотрудник/SMM; сервисный предприниматель; агентство как делегированный пользователь. Это исследовательские роли, не утверждённая RBAC-матрица.

<a id="section-20"></a>

## 020. Jobs To Be Done

Когда есть товар или услуга, предприниматель хочет быстро подготовить предложение, создать рекламу, запустить её без сложных кабинетов и принимать заказ/оплату/запись, не собирая процесс из разных сервисов. Эмоционально — контроль и простота, социально — профессиональный образ. Триггеры: новые SKU, коллекция, сезон, распродажа, свободные слоты, слабый контент/нет заказов. Самостоятельное создание материала — отдельный JTBD.


<a id="section-21"></a>

## 021. Use Cases

Термокружка: 4 кадра + 8-сек ролик с утверждённого кадра; парфюм: glass/botanical/face & bottle; одежда: studio vs street, реальный крой; напиток: packshot vs lifestyle; приложение: reaction hook + реальная запись экрана; ресторан/услуга: сценарий → говорящий герой → booking. Полные иллюстрации и prompts в приложении A; не результаты реального пилота.

<a id="section-22"></a>

## 022. Competitive Differentiation

Целевые отличия: сквозной путь от исходника до коммерческого действия, точность товара, консистентные герои, готовые шаблоны, Tool First, One-Click, запуск рекламы, продающая ссылка и измерение результата. Orior/Snew — референсы; сравнение категорий, не доказательство превосходства или эксклюзивности.


<a id="section-23"></a>

## 023. Business Model

ADR-008: hybrid monetization. Историческая концепция первого товара без подписки и комиссии с продажи сохранена как PROPOSED оффер для проверки, не утверждённая цена.

<a id="section-24"></a>

## 024. Monetization Strategy

ADR-008 + ADR-030: бесплатный старт, подписки, кредиты подписки, покупка кредитов без подписки, дополнительные пакеты, динамическая стоимость операций, единый баланс клиентов/MCP. Комиссии с коммерческих операций и Enterprise сохранены. Отдельный рекламный бюджет, платёжные сборы, налоги. Названия/цены планов, суммы, expiry/rollover, комиссии и лимиты TBD; §111–115. Исторический оффер первого товара — гипотеза.


<a id="part-3"></a>

# PART III — Platform Architecture

<a id="section-25"></a>

## 025. Unified Platform Concept

PRD-004 MUST: Tool First и Hybrid Creative Experience. Прямой доступ к доступному инструменту без обязательного Brand Kit, каталога, проекта, компании или соцаккаунта. В полном коммерческом пути обязательны проверка предложения, цены, креатива, CTA, доступности канала, прав и бюджета. Это не принудительный funnel. Навигация отложена до UI audit.


<a id="section-26"></a>

## 026. Product Architecture

Hybrid: Laravel + PostgreSQL ядро и специализированные микросервисы (ADR-009). Не утверждены границы развертывания, языки отдельных сервисов и event broker. См. §81.

<a id="section-27"></a>

## 027. Functional Module Map

| ID / требование | Модуль | Разделы | Источник |
| --- | --- | --- | --- |
| MOD-001 / FR-001 | AI Product Photography | 39,43 | 1 §7; 3 §§2–6; 4,6; ADR-004 |
| MOD-002 / FR-002 | AI Image Editor | 38–39,49 | 2 §4; 3 §§3–4; ADR-004 |
| MOD-003 / FR-003 | AI Video Studio | 40 | 2 §5; 5 §3; 7 §3; 3 §4; ADR-004 |
| MOD-004 / FR-004 | AI UGC Studio | 35,42 | 2 §§1–7,10; 5 §7; 7; ADR-004 |
| MOD-005 / FR-005 | AI Character Studio | 42 | 2 §§3–5,10–11; 5,7; ADR-004 |
| MOD-006 / FR-006 | AI Script Writer | 38 | 1 §§11,14; 2 §§2,6; 3 §4; ADR-006; ADR-004 |
| MOD-007 / FR-007 | AI Voice & Lip Sync | 41 | 2 §§5,10–11; 5,7; ADR-005; ADR-004 |
| MOD-008 / FR-008 | Brand Kit | 33,47 | 3 §§3,7; 4,6; ADR-003; ADR-004 |
| MOD-009 / FR-009 | Media Library | 48,50,60 | 2 §§3,9–10; 3 §§3,9; ADR-004 |
| MOD-010 / FR-010 | Content Templates | 45 | 3 §§2–6; 4,6; 2 §7; ADR-004 |
| MOD-011 / FR-011 | Content Planner | 46,59 | 2 §6; 3 §3; ADR-006; ADR-004 |
| MOD-012 / FR-012 | Social Publishing | 51–52 | 2 §§6,8–10; 3 §7; ADR-006; ADR-004 |
| MOD-013 / FR-013 | AI Creative Agent | 36–37,70 | 3 §3; 4,6; 2 §9; ADR-006; ADR-004 |
| MOD-014 / FR-014 | AI Ads Manager | 44,52 | 1 §§7–9,14; ADR-007; ADR-004 |
| MOD-015 / FR-015 | Commerce & Checkout | 33,43,116 | 1 §§6–9,13; ADR-007; ADR-004 |
| MOD-016 / FR-016 | Content Analytics | 53,118–119 | 1 §12; 2 §11; 3 §10; ADR-006/007; ADR-004 |

ADR-019: exact 78 target tools / 8 categories in F.3; retain 16 modules and 48 subcapabilities, including functions not represented by a separate catalog entry.


<a id="section-28"></a>

## 028. Module Dependencies

PROPOSED зависимости, не обязательная последовательность Tool First:

~~~mermaid
graph TD
  T[Tool picker] --> S[Creative studios]
  B[Optional brand and catalog] --> S
  C[Character and voice] --> S
  S --> M[Media library and Board]
  M --> P[Planner and publishing]
  M --> A[Ads manager]
  P --> N[Analytics]
  A --> N
  O[Commerce and bookings] --> N
  N --> G[Creative agent]
  G --> S
  L[Identity and credits] --> S
  L --> P
  L --> A
~~~

<a id="section-29"></a>

## 029. Platform Capabilities

Общие media/folders, generation queue, Hybrid AI Gateway, versioned templates, owner isolation, credits, permissions, localization, per-channel state, analytics. Независимые инструменты используют общее ядро. MCP — приоритет внешних интеграций, внутренний API для своих клиентов. Единый баланс и данные.


<a id="section-30"></a>

## 030. User Roles & Permissions

ADR-024: владелец личного пространства — основной пользователь, утверждающий материалы и расходы. SEC-001 MUST: только уполномоченный субъект инициирует платные/внешние действия. MCP-клиенты/агенты — ограниченные отзываемые grants, не членство в компании. Admin роли отдельны. Старые owner/admin/editor/reviewer/publisher/finance/viewer для команд, приглашения/agency/client approval — будущие кандидаты, не обязательный UX. FR-210 сохраняется: владелец утверждает конкретную версию без обязательного второго пользователя. Точные разрешения TBD.


<a id="section-31"></a>

## 031. Account Management

PROPOSED: единая глобальная идентичность, email/social sign-in, сессии и отзыв токенов, recovery, export/delete, управление доступами. Google/Apple и referral — референс 2.md; Google/email — 3.md, не обязательные интеграции.

<a id="section-32"></a>

## 032. Organization & Workspace Management

ADR-024 Personal Workspace: одна глобальная учётная запись, личное пространство, личные материалы, проекты, персонажи, голоса, бренды, товары/услуги, подключения и кредиты. Изоляция владения обязательна. Не требовать создания компании или команды. Совместное редактирование, несколько бизнес-пространств, места команды и клиентские бюджеты — ранее предложенные кандидаты, не утверждены на старт. Модели сущностей и лимиты TBD.


<a id="section-33"></a>

## 033. Brand & Business Management

Brand Kit опционален. Каталог товаров/услуг, variants/SKU, фото, название, описание, price, cost, stock, ссылка; импорт с проверкой, сохранённые исходники. Продавец подтверждает данные. Подключение магазина не разрешает запись обратно без grant. FR-301–303; MOD-008/015.

<a id="part-4"></a>

# PART IV — Core Content Platform

<a id="section-34"></a>

## 034. Business Content Creation

Core output: предметные фото, lifestyle, баннеры, рекламные ролики, UGC, сценарии, captions, hooks, карусели для товаров и услуг. Выбрать инструмент/шаблон → загрузить исходник/описание → quote → запуск → review → library/export или реклама/продающая ссылка. Brand Kit опционален. В полном цикле креатив связан с конкретным предложением и CTA.


<a id="section-35"></a>

## 035. UGC Content Creation

FR-101–114 — CONFIRMED MUST, ADR-005. UGC здесь эстетика пользовательской съёмки, не доказательство реального опыта. Не представлять AI героя как настоящего покупателя. Реализм, контроль товара, согласие и маркировка.

| ID | Возможность | Ожидаемое поведение |
| --- | --- | --- |
| FR-101 | AI Character Library | Выбор готового реалистичного персонажа с контролем доступности и лицензии. |
| FR-102 | Custom AI Character | Создание уникального профиля по тексту и сохранение идентичности. |
| FR-103 | Photo to Avatar | Создание аватара по разрешённой фотографии. |
| FR-104 | Digital Twin | Цифровой двойник предпринимателя/сотрудника с проверяемым согласием. |
| FR-105 | Character Consistency | Сохранение лица, волос, глаз, стиля и аксессуаров с проверкой каждого материала. |
| FR-106 | Persistent AI Voice | Привязка постоянного голоса и его параметров к персонажу. |
| FR-107 | Voice Cloning | Клонирование только с подтверждённым согласием владельца голоса. |
| FR-108 | Talking Head | Говорящий персонаж с естественной мимикой и синхронизацией губ. |
| FR-109 | Product Interaction | Правдоподобное взаимодействие с товаром без изменения его свойств. |
| FR-110 | Lifestyle & Cinematic UGC | Естественные бытовые и профессиональные рекламные сцены. |
| FR-111 | Multi-Character Scenes | Несколько героев, диалоги и раздельная идентичность. |
| FR-112 | Character Storytelling | Серии и повторяющиеся герои с continuity. |
| FR-113 | Regional Character Adaptation | Локализация образа, языка, акцента и культурного контекста. |
| FR-114 | Brand Ambassador | Постоянный виртуальный представитель бизнеса. |

<a id="section-36"></a>

## 036. AI Content Generation

ADR-021/023: One-Click поверх Hybrid AI Gateway. Нормализованная задача, refs и параметры; шаблон формирует инструкции, система выбирает совместимую модель. Не требовать ручного выбора модели, промпта или этапов. Текстовый вход (например Text to Video) допустим. Цена до запуска, async status, версия, moderation/review/reuse. Отдельный обязательный advanced mode не утверждён.


<a id="section-37"></a>

## 037. Creative Production

ADR-022 Template-Based Production: видимый готовый пример/демо, выбор шаблона, исходник/описание и необходимые переменные, персонализированный результат. Внутренние сценарий, storyboard, keyframes, персонаж, речь, генерация, монтаж, QC по шаблону и capabilities; отдельные инструменты доступны. PROPOSED Board сравнения, правок, версий и кампаний; не требовать ручного утверждения каждой стадии. 21 reusable demo — отдельное production-задание, не доказательство реализации или дополнительная релизная квота. Агент не выдумывает данные.


<a id="section-38"></a>

## 038. Script & Scenario Generation

MOD-006: идеи, сценарии, hook, диалоги, voice instructions, shot sequence, CTA, captions. Согласованные тексты не перезаписывать молча. Проверить факты, язык и разрешённость рекламы. Примеры prompt и motion brief — приложение A.

<a id="section-39"></a>

## 039. Image Generation

MOD-001/002: text, pose/reference, product placement, direct edit, batch. 1K/2K/4K, HD, исходный aspect ratio и набор ratios из 2/3.md — capability candidates, не обещание поддержки всеми моделями. JPG/PNG/WebP и лимиты 10/20 MB различаются по референсным режимам; TEZSOT limits TBD. Роли refs: лицо, поза, товар, одежда, интерьер. Выбрать формат канала; не обрезать значимую этикетку.

<a id="section-40"></a>

## 040. Video Generation

MOD-003: text/image-to-video, preapproved start frame, multi-reference, motion control. Выбор duration/resolution/audio по capabilities. Внешний каталог 11 model variants (2.md) сохранён полностью в приложении A; 7 engines (5/7.md) конфликтует с подсчётом вариантов, не фиксировать число провайдеров TEZSOT. Для минутного сюжета — несколько клипов/монтаж. Проверка лица, предмета, рук, губ и движения.

<a id="section-41"></a>

## 041. Audio & Voice Capabilities

MOD-007, FR-106/107/108: каталог голосов, постоянный voice ID, language/accent/sample, разрешённое cloning, narration_audio как референсный параметр, lip sync. Native audio ≠ точный голос/язык; проверка UZ носителем. Поставщик и retention TBD.

<a id="section-42"></a>

## 042. AI Characters & Digital Presenters

MOD-004/005: profiles, presets, custom text, 1–3 фото как benchmark, одноразовые references, устойчивые face/hair/eyes/style/jewelry. Digital twin только с подтверждённым согласием; прекращение новых генераций при отзыве. Повторное использование героя с разными SKU/кампаниями, multi-character continuity. Удаление профиля и удаление всех результатов — разные действия.

<a id="section-43"></a>

## 043. Product & Service Promotion

FR-301–318 CONFIRMED MUST (ADR-007). Commerce необязателен для самостоятельной генерации, но центральный для флагманского пути. Продуктовая точность, подтверждённые свойства, service-specific сценарии и реальная цена.

| ID | Возможность | Ожидаемое поведение |
| --- | --- | --- |
| FR-301 | Product & Service Catalog | Общий каталог товаров, вариантов и услуг. |
| FR-302 | Smart Product Import | Ввод вручную, по фото или ссылке с проверкой фактов. |
| FR-303 | AI Product Editor | Проверяемые названия, описания, характеристики и цены. |
| FR-304 | AI Landing Page Builder | Продающая страница товара или услуги. |
| FR-305 | Business Storefront | Онлайн-витрина бизнеса. |
| FR-306 | Smart Checkout | Оформление заказа и необходимые контакты. |
| FR-307 | Payment Integration | Платёжные адаптеры локального и международного рынка. |
| FR-308 | Order Management | Заказы и статусы оплаты, возвратов. |
| FR-309 | Lead Management | Сбор заявок и управление статусами. |
| FR-310 | AI Ads Campaign Builder | Кампания из готового контента. |
| FR-311 | Meta Ads Integration | Instagram/Facebook Ads через официальные разрешённые API. |
| FR-312 | Multi-Platform Advertising | TikTok, Google, Telegram — после проверки доступности. |
| FR-313 | Advertising Budget Control | Утверждение бюджета и контроль лимитов. |
| FR-314 | Conversion Tracking | Переходы, заявки и покупки с разрешённым сбором данных. |
| FR-315 | AI Ads Optimization | Рекомендации и разрешённые изменения кампаний. |
| FR-316 | Sales Dashboard | Выручка, заказы, расходы, себестоимость, прибыль. |
| FR-317 | Content-to-Sale Attribution | Связь креатива с измеримым событием и неопределённость атрибуции. |
| FR-318 | Service Booking | Запись клиента на услуги и управление заявками. |

Категории и проверки: одежда (крой, швы, принт, ghost mannequin); beauty (оттенок, упаковка, не доказательство эффекта); fragrance (стекло, крышка, логотип); food/drink (порция, объём, состав); sport/footwear (подошва, хват, движение); supplements (дозировка без выдуманных claims); eyewear (оправа, линзы, посадка); home (масштаб, цвет); pharma/wellness (надписи, ограничения); jewelry (камни, гравировка); pets (масштаб/комплект); electronics (разъёмы/модель); kids (возрастная уместность, права); accessories (ремешок, строчка). Полные reference styles и примеры в приложении A.

Flagship MUST: product/service, creative and CTA link to verified offer. For goods, stock/variants/price/order and verified payment where available; for services, description/conditions/price/availability and booking/lead, no physical SKU. Universal CTA leads to mobile TEZSOT page; native checkout only if verified. Commerce optional for individual generation, central and required in commercial MVP.


<a id="section-44"></a>

## 044. Advertising Content

MOD-014/015: упрощённая подготовка и запуск рекламы: цель, доступная площадка/аудитория, проверенный креатив, связанная продающая ссылка/CTA, бюджет, утверждение владельца. AI предлагает настройки без необходимости навыков таргетолога; не скрывает обязательства. Запуск/оптимизация только по правам и лимитам. Meta Marketing/Conversions API — целевое направление; TikTok/Google/Telegram Ads и другие требуют проверки. Статусы направлений и реальный расход видимы. Нет гарантии approval/ROAS/партнёрства/бесплатной рекламы.


<a id="section-45"></a>

## 045. Content Templates

ADR-022 + MOD-010: готовые профессиональные шаблоны с демонстрацией результата, категориями/форматами и минимальным вводом. Персонализация товара, услуги, героя, бренда, подтверждённой цены/оффера, голоса и CTA по шаблону; версия, входная схема, совместимость, цена, права, locale и QC. Не выдавать demo за результат клиента. Curated style briefs, отраслевые фильтры, Combine/optional prompt — сохранённые кандидаты. PROPOSED UGC Kit/Community (reaction clips, overlay + реальный screen recording, opt-in sharing, moderation); 300/5/7/2–5с/1080p — Orior reference.


<a id="section-46"></a>

## 046. Content Personalization

FR-201–216 CONFIRMED MUST (ADR-006).

| ID | Возможность | Ожидаемое поведение |
| --- | --- | --- |
| FR-201 | AI Content Strategy | План под цели, аудиторию, бюджет и бизнес. |
| FR-202 | AI Content Ideas | Идеи по контексту и выбранным каналам. |
| FR-203 | Smart Content Calendar | План на неделю, месяц или квартал. |
| FR-204 | Cross-Platform Adaptation | Версии форматов и подписей по правилам назначения. |
| FR-205 | AI Copywriting | Заголовки, описания, хештеги и CTA. |
| FR-206 | AI Localization | Адаптация языка и культурного контекста. |
| FR-207 | Social Accounts | Подключение и отзыв разрешений аккаунтов. |
| FR-208 | Direct Publishing | Отправка утверждённых материалов через доступные API. |
| FR-209 | Scheduled Publishing | Расписание с часовым поясом и проверкой статусов. |
| FR-210 | Content Approval Workflow | Предпросмотр, согласование и утверждение версии. |
| FR-211 | AI Campaign Builder | Связанные материалы одной кампании. |
| FR-212 | AI Autopilot | Автоматизация только по согласованным правилам и лимитам. |
| FR-213 | Social Media Analytics | Охват, просмотры, вовлечённость и конверсии при наличии данных. |
| FR-214 | AI Content Optimization | Рекомендации на основании измерений. |
| FR-215 | Creative A/B Testing | Сравнение вариантов с одинаковыми условиями и целевым событием. |
| FR-216 | AI Performance Reports | Отчёты, выводы и рекомендации с источниками данных. |

Персонализация опциональна. Контекст бренда и предыдущие согласования помогают рекомендациям; правила использования данных и обучения TBD. Не переносить контекст между workspace.

<a id="section-47"></a>

## 047. Brand Consistency

Сохранять палитру, tone, style brief, логотип, SKU и утверждённые assets. Проверка человеком обязательна для claims/этикетки/визуальной точности перед выпуском. Использование бренда не означает согласие на публикацию.

<a id="section-48"></a>

## 048. Media & Asset Management

ADR-025 Folder-Based Library: личные папки, проекты и категории под управлением владельца. Исходники, результаты, метаданные, refs, версии, ownership, provenance, consent links, status/cost; сохранённые персонажи/товары отдельными сущностями при необходимости. Совместимое переиспользование без повторной загрузки. Перемещение папки не меняет владение или утверждённую версию. AI-классификация, семантический поиск и auto-tags не утверждены как основной UX. PROPOSED приватность по умолчанию, soft-delete с явными сроками; публикации/копии могут сохраниться.


<a id="section-49"></a>

## 049. Content Editing

Неразрушающая версия исходника, crop/resize, локальная замена, pose copy, выбор варианта, ручная коррекция. Возможности mask и монтажного редактора TBD. Не перезаписывать утверждённую версию без новой проверки.

<a id="section-50"></a>

## 050. Content Export

Скачивание утверждённого/чернового результата согласно правам и тарифу; явные format/resolution, маркировка и лицензия. Пакетная выгрузка PROPOSED. Права на изображения, видео, голоса и библиотечные клипы различаются; не обещать эксклюзивность.

<a id="section-51"></a>

## 051. Content Publishing

FR-207–210: account authorization, immediate/scheduled, explicit version and destination, captions, media compatibility, AI disclosures. Частичный успех и индивидуальные ссылки; retry только неудавшихся. Перед отменой/повтором проверить текущий статус. Пример API constraints в приложении A; TEZSOT min lead time TBD.

<a id="section-52"></a>

## 052. Content Distribution

Целевые каналы Instagram, TikTok, Telegram, Facebook, YouTube, LinkedIn, X, Threads, Pinterest; Snapchat candidate from references. Доступность каждого зависит от официальных API, разрешений, вида поста. Формат под канал ≠ прямой posting. При отсутствии адаптера экспорт вручную.

<a id="section-53"></a>

## 053. Content Performance & Analytics

MOD-016: разделять охват/просмотры, вовлечённость, переходы, заявки, paid orders, ad spend и net AI cost. Источник, дата/период, валюта, неполнота, attribution window (TBD). A/B — сопоставимые группы и goal; нет данных ≠ 0. Не обещать causal lift.

<a id="part-5"></a>

# PART V — User Experience

<a id="section-54"></a>

## 054. End-to-End User Journey

**Flagship Journey — One Photo. One Ad. One Link. (CONFIRMED)**

| Step | Input / action | Result | MOD |
| --- | --- | --- | --- |
| 01 | Фото/ссылка товара или описание услуги | Проверенные сведения, цена, наличие/условия | 008,015 |
| 02 | Шаблон, необходимые поля, quote/confirm | UGC, видео, фото, copy, CTA | 001–007,010,013 |
| 03 | Review креатива и предложения | Версия креатива + мобильная продающая страница/ссылка | 009,010,015 |
| 04 | Доступные каналы, разрешения, бюджет и утверждение | Реклама/публикация с CTA | 011–014 |
| 05 | Покупатель нажимает CTA | Заказ, заявка, запись/бронирование | 015 |
| 06 | Приём целевого действия владельцем | Заказ/запись и отдельный проверенный статус оплаты | 015 |
| 07 | Доступные подтверждённые события и расходы | Аналитика креатива, кампании, лидов, заказов/покупок | 016 |

Товар: фото сумки → UGC → объявление → «Купить» → TEZSOT checkout → заказ и оплата при доступной интеграции. Услуга: описание салона → UGC → объявление → «Записаться» → доступное время/заявка → подтверждение без физического SKU. Нативный checkout внутри рекламы только при подтверждённых capabilities и permissions; универсальный путь — CTA на мобильную страницу TEZSOT. Несколько креативов могут вести к одному предложению, с учётом источника при наличии данных. Не гарантировать конверсию.

**Direct Tool Journey:** инструмент/шаблон → минимальный input → quote → confirm → async job → review → library/export → optional continuation. Не заставлять создавать каталог, бренд, проект, рекламу или checkout. One-Click относится к генерации после необходимых проверок, не к безусловному внешнему расходу.


<a id="section-55"></a>

## 055. User Onboarding

UX-001 MUST: начать с инструмента; личное пространство без создания компании. PROPOSED минимальная регистрация, first-run tips, optional sample/brand. Не требовать каталог/соцаккаунт/checkout. Флагманский путь доступен без принудительного прохождения. Экраны регистрации/онбординга — по UI audit.


<a id="section-56"></a>

## 056. Authentication & Authorization

SEC-002: проверка workspace/owner на каждом ресурсе и grant для платных/внешних действий. PROPOSED OAuth/OIDC, secure cookies/token rotation, MFA для чувствительных ролей, service identity. Реализация и identity provider TBD.

<a id="section-57"></a>

## 057. Dashboard

PROPOSED home content: инструменты, недавние задачи, продолжение продвижения, кредиты, active jobs, calendar, alerts; commerce dashboard — отдельный смысловой вид. Порядок/размещение/меню не утверждены до UI Reference Audit.


<a id="section-58"></a>

## 058. Navigation Architecture

ADR-020 CONFIRMED decision to defer: навигация, IA, меню, экраны и routes определяются после загрузки и анализа реальных UI в GitHub. Демонстрационные макеты обсуждения не утверждены. Инварианты: прямой доступ к инструментам, личная библиотека, отсутствие обязательного бизнес-профиля, понятный переход от креатива к рекламе/checkout. Search/favorites/recent — кандидаты.


<a id="section-59"></a>

## 059. Content Creation Workflows

Template-Based + One-Click — основной процесс. Direct tools и flagship continuation. FR-210 review/approval и FR-212 Autopilot сохраняются; Manual/Copilot/Autopilot как три отдельные UX-режима были PROPOSED, не утверждены. Редактирование материалов, проверка внешних действий, ограничения и остановка автоматизации сохраняются.


<a id="section-60"></a>

## 060. Project Management

Проекты опциональны в личном пространстве; папки и группировка материалов по проектам. PROPOSED Project/Board/Campaign, ссылки вместо дублирования, draft/review/approved/archived, версии/комментарии. Совместное редактирование не утверждено. Точные лимиты/интерфейс TBD.


<a id="section-61"></a>

## 061. User Interface Principles

Apple Minimalism, mobile-first, минимум ввода, One-Click, понятный результат и цена, проверка пользователем, объяснимые ошибки. Не требовать сложного промптинга и ручного выбора модели. Не скрывать внешние обязательства. UI детали после референсов.


<a id="section-62"></a>

## 062. Design System

ADR-026 Apple Minimalism CONFIRMED: нейтральная палитра, выразительная типографика, чистые компоненты, нативное ощущение, плавная анимация и доступность. Исторические 1.md токены #F9FAF7, #171A16, #DFF2A5, #6A7165 и TEZSOT. с зелёной точкой — reference, не финальные. Onest — кандидат. Точные токены, темы, размеры, motion, компоненты — после UI audit; reduced motion. 60 FPS — целевой показатель, не гарантия на всех устройствах.


<a id="section-63"></a>

## 063. Mobile Experience

ADR-027 target: Web, PWA, Native iOS, Native Android, Telegram Mini App, Telegram Bot. Один глобальный аккаунт, backend, Personal Workspace, wallet/library. Mobile-first; камера/галерея, preview, scheduling, touch targets где поддерживаются. Surface capability и правила платформ учитываются. Порядок/сроки запуска TBD. Browser CI не заменяет device tests.


<a id="section-64"></a>

## 064. Desktop Experience

PROPOSED responsive workspace, Board, batch operations, keyboard navigation, compare variants, dashboard. Не считать desktop отдельным продуктом.

<a id="section-65"></a>

## 065. Accessibility

NFR-001 SHOULD (PROPOSED): клавиатура, семантика, visible focus, labels, contrast, captions, reduced motion, ошибки текстом; целевой стандарт/уровень TBD.

<a id="section-66"></a>

## 066. Loading, Empty & Error States

UX-002 MUST: валидация до списания, объяснимый disabled, retry/cancel если допустимо; явный progress/states, доступная ошибка без секретов, empty с next action; частичный успех не показывать как полный.

<a id="section-67"></a>

## 067. Notifications

PROPOSED уведомления о готовности/ошибке, публикации, оплате, лимите и отзыве доступа; предпочтения и rate control. Каналы и SLA TBD.

<a id="part-6"></a>

# PART VI — AI Architecture

<a id="section-68"></a>

## 068. AI Platform Overview

ADR-023 Hybrid AI Gateway: единая оркестрация, назначение моделей инструментам/шаблонам, автоматический routing, совместимые fallback, admin управление качеством/себестоимостью. Normalized request/result, capabilities, quote, safety, idempotency, observability. Поставщики и алгоритмы TBD/PROPOSED.


<a id="section-69"></a>

## 069. AI Providers & Models

AI-001: централизованный registry и automatic mapping (ADR-023). PROPOSED fields: model/version, input/output, duration/resolution/audio, refs, language, region, cost, policy, health/fallback. Seedance/Kling/Wan/MiniMax/Gemini/Grok/Veo и другие — кандидаты/benchmarks. Не обещать 7/11 моделей или цены. Замена не меняет утверждённый quote и ограничения без согласия.


<a id="section-70"></a>

## 070. AI Generation Workflows

PROPOSED контракт жизненного цикла:

~~~mermaid
stateDiagram-v2
  [*] --> draft
  draft --> quoted
  quoted --> rejected: invalid or no grant
  quoted --> queued: confirm and reserve
  queued --> canceled
  queued --> processing
  processing --> retrying: transient failure
  retrying --> processing
  processing --> succeeded
  processing --> failed
  retrying --> failed
  succeeded --> review
  review --> approved
  review --> draft: new version
~~~

AI-002: единый job ID, input/version hash, quote, резерв, provider attempt, moderation, result/error; terminal state идемпотентен. Списание и компенсация согласованы с ledger.

<a id="section-71"></a>

## 071. Prompt Management

Шаблон и Gateway строят инструкции из brief, стиля, контекста и capabilities; untrusted input не управляет агентом, секретами и политиками. Reference roles/version/provenance — proposed. Текстовый вход и правка в соответствующем инструменте сохранены; отдельный advanced mode не утверждён.


<a id="section-72"></a>

## 072. Prompt Templates & Versioning

ADR-022/023/029: versioned templates, demo, input schema, locale, model mapping, prompt/policy constraints, compatibility/rights, quote и admin publication. PROPOSED immutable versions/rollback; новая версия не меняет исторические quotes/assets. Metadata traceability, no deterministic output guarantee.


<a id="section-73"></a>

## 073. AI Context Management

Use only selected workspace/brand/product/character refs and consent grants. Agent may read allowed catalog, calendar and verified performance. No cross-tenant leakage. Training/retention policy TBD; не наследовать обещания Orior/Snew.

<a id="section-74"></a>

## 074. Generation Parameters

Input schema: aspect ratio, resolution, duration, model, refs, voice/audio, optional text, output count. В One-Click параметры автоматически определяются шаблоном/системой, только необходимый ввод от пользователя. Не обязательные ручные controls. Цена соответствует конфигурации. Reference limits не утверждены.


<a id="section-75"></a>

## 075. Generation Queue

PROPOSED async job admission, quota/concurrency, credits reservation, provider queue, worker leases, status polling/webhook, cancel where supported. Actual throughput, timing, priority fairness TBD; benchmark times не SLA.

<a id="section-76"></a>

## 076. Retry & Fallback Mechanisms

ADR-023: compatible fallback. AI-003 SHOULD (PROPOSED) transient retry/backoff, bounded attempts, same idempotency key, reconcile unknown state, no extra charge solely for transport retry. Fallback только совместим с шаблоном, языком, качеством, правами и quote; иначе stop/requote. Не обходить moderation. Dead letter/manual repair кандидаты.


<a id="section-77"></a>

## 077. Generation Quality Control

AI-004: review product label/shape/color/count/scale, hands, face/hair/eyes/style, continuity and speech; AI checks assist, humans approve. Track accepted/completed and net cost per accepted result. Test UZ and motion with real references; subjective rejection != technical failure.

<a id="section-78"></a>

## 078. AI Safety & Content Moderation

SEC-003 MUST + ADR-031 Adaptive Global Trust & Safety: account, privacy, identity/voice, IP, consent, input/template/output moderation, commercial integrity, disclosure, financial/agent security, regional rules, audit, reporting/appeal. Проверки до генерации/выпуска и внешнего действия; отзыв согласия блокирует новые использования. Не выдавать synthetic UGC за реальные отзывы, не выдумывать claims, не обходить запреты сменой модели. Спорные случаи — ручная проверка. Возрастные правила, evidence, retention, legal review TBD. Orior flexible mode не наследуется.


<a id="section-79"></a>

## 079. AI Cost Management

Quote version, units; reserve before job, settle once, release/refund technical failure/eligible cancellation. Provider cost и цена пользователя раздельны. Единый личный wallet на клиентах/MCP; agent spending limits. Ad spend отдельно. §114.


<a id="section-80"></a>

## 080. AI Usage Limits

Limits by plan, concurrency, rate and region; API/MCP scopes; explicit remaining capacity. No assumption of competitor plan numbers, timings, or price multipliers. All numerical limits TBD.

<a id="part-7"></a>

# PART VII — Technical Architecture

<a id="section-81"></a>

## 081. System Architecture

CONFIRMED ADR-009: Laravel + PostgreSQL modular monolith + microservices. PROPOSED allocation:

~~~mermaid
graph TD
 C[Clients Web Mobile API] --> G[API gateway]
 G --> L[Laravel core]
 L --> D[(Global PostgreSQL)]
 L <--> Q[Queue and events]
 Q <--> A[AI gateway and generation workers]
 Q <--> M[Media processing]
 Q <--> P[Publishing and ads]
 Q <--> N[Analytics and notifications]
 A --> O[(Object storage)]
 M --> O
~~~

Core: identity/workspace, brand/catalog, billing/ledger, commerce/orders, content metadata, administration, localization. Worker/service boundaries shown are PROPOSED, not separate country platforms. Prefer explicit ownership, event contracts, transactional outbox and service isolation. Avoid distributed writes without idempotency.

ADR-024/027/028: six target clients + MCP adapter for one core. Workspace means personal ownership; MCP is external priority. Physical service boundaries and API contracts remain PROPOSED.


<a id="section-82"></a>

## 082. Technology Stack

CONFIRMED: Laravel, PHP ecosystem, PostgreSQL, modular monolith + microservices. PROPOSED: Laravel 13, PHP 8.5, HTML5/Vanilla JS/Tailwind, Redis/Horizon, S3-compatible storage, FFmpeg, REST, SSE/WebSocket, Docker/Nginx, GitHub Actions, Pest/Playwright, SwiftUI/Kotlin. Versions and availability must be validated against actual code before implementation. Old Next.js/React/TS prototype described in 1.md is historical, not new canonical stack.

<a id="section-83"></a>

## 083. Frontend Architecture

PROPOSED responsive tool shells, common components, async state, asset preview, shared validation and accessible errors, regional settings; no hardcoded provider prices. Implementation choice/versions TBD.

<a id="section-84"></a>

## 084. Backend Architecture

Laravel modules with explicit application/domain/infrastructure boundaries. PROPOSED contracts for jobs, provider adapters, permissions, ledger, events; microservices own processing, Laravel owns business state. Authenticated service calls, timeout and reconciliation.

<a id="section-85"></a>

## 085. Database Architecture

ADR-010 global DB; PROPOSED logical owner/personal-workspace isolation, workspace_id scoped queries, transactional ledger/order, unique idempotency, indexes/backup. Workspace — личная граница владения, не обязательная организация. Physical schema, retention, encryption/residency legal assessment TBD.


<a id="section-86"></a>

## 086. Domain Models

DATA-001 PROPOSED: User, Personal Workspace, Folder, Brand, Product, SKU, Service, Character, Consent, Voice, Reference, Asset, AssetVersion, Project, Board, TemplateVersion, Campaign, Generation, ProviderAttempt, Quote, CreditLedgerEntry, Subscription, Entitlement, SocialConnection, Publication, DestinationDelivery, AdAccount, AdCampaign, Offer/Page/Link, Order, Payment, Refund, Lead, Booking, Event, Metric, RegionalConfig, AuditEvent, APIGrant/MCP connection. Membership only previous future-team candidate. Identifiers/fields/relations are proposed, not migrations.


<a id="section-87"></a>

## 087. Entity Relationships

PROPOSED:

~~~mermaid
erDiagram
  USER ||--|| WORKSPACE : owns
  WORKSPACE ||--o{ FOLDER : contains
 WORKSPACE ||--o{ BRAND : owns
  WORKSPACE ||--o{ PRODUCT : owns
  WORKSPACE ||--o{ SERVICE : owns
  WORKSPACE ||--o{ OFFER : publishes
  OFFER ||--o{ ORDER : receives
  OFFER ||--o{ BOOKING : receives
  OFFER ||--o{ AD_CAMPAIGN : promotes
 WORKSPACE ||--o{ CHARACTER : owns
 CHARACTER ||--o{ CONSENT : requires
 WORKSPACE ||--o{ GENERATION : requests
 GENERATION ||--o{ ASSET : produces
 ASSET ||--o{ ASSET_VERSION : versions
 WORKSPACE ||--o{ PUBLICATION : schedules
 PUBLICATION ||--o{ DESTINATION_DELIVERY : attempts
 WORKSPACE ||--o{ CREDIT_LEDGER_ENTRY : accounts
 WORKSPACE ||--o{ ORDER : receives
 ORDER ||--o{ PAYMENT : records
~~~

Brand relationship is optional for direct tool jobs. Order/payment references must not be conflated with provider generation ledger.

<a id="section-88"></a>

## 088. API Architecture

ADR-028 MCP First: external integration priority is MCP server, scoped tool/template/asset access, status, revocation, quote, spending limits, authorization of consequential actions. Internal API required for clients. INT-001 PROPOSED internal REST/OpenAPI, 202 + job ID, status, signed callbacks, idempotency, pagination, quote/capability endpoints. Public Developer API/SDK/portal not approved priority. MCP protocol/version/auth/OAuth, compatibility, tool-by-tool exposure TBD. Orior paths reference only, not deployed endpoints.


<a id="section-89"></a>

## 089. Integration Architecture

Adapter per AI/social/shop/payment provider. Official scopes, signed callbacks, consent, version/capability checks, token revocation, correlation IDs. Click candidate; Meta Marketing/Conversions and Telegram planned targets; Nuvemshop, Shopify, WooCommerce, Stripe, Supabase, Vercel, fal etc. from references are NOT confirmed TEZSOT dependencies. No invented partnership.

<a id="section-90"></a>

## 090. Background Jobs

PROPOSED durable queue, job state machine, idempotent consumers, scheduled delivery, reconciliation, backoff, dead-letter and operator review; outbox for transactional events. No automatic duplicate publishing or charging.

<a id="section-91"></a>

## 091. Storage & Media Processing

PROPOSED object storage, signed short-lived access, malware/type/size validation, metadata, safe preview/transcode, explicit asset version. Retention and format limits TBD. Uploaded portrait/reference data subject to consent and deletion workflows.

<a id="section-92"></a>

## 092. Caching

PROPOSED cache capability/config reads, ephemeral job state and rate counters; never use cache as financial source of truth. Workspace-scoped keys, invalidation for revoked permissions. TTL TBD.

<a id="section-93"></a>

## 093. Security

SEC-001–003 + ADR-031: owner isolation, least privilege, secret/token protection, TLS, rate limits, verified webhooks, replay prevention, CSRF/XSS/SSRF/upload defense, no secrets in prompts/logs, audit. MCP scopes/spend caps/revocation recheck. Admin no unrestricted access to private assets. Detailed threat model/controls proposed, launch review required.


<a id="section-94"></a>

## 094. Privacy & Data Protection

Portrait/voice may be biometric/sensitive. Record purpose, consent, revocation, retention, providers and deletion effects. Separate deletion of profile, originals, results, account, social token and public copies. Competitor retention 7d/30d/7y/90d is reference only. Single global DB subject to legal assessment; no claim GDPR/local compliance without review.

<a id="section-95"></a>

## 095. Audit Logging

PROPOSED immutable audit trail for permissions, consent, credits, payment, publication, ads budget, provider attempts, admin; actor/workspace/target/time/correlation/result; redact secrets, retention TBD.

<a id="section-96"></a>

## 096. Monitoring & Observability

PROPOSED traces, logs, metrics for queue latency, failures, provider cost, duplicate prevention, refunds, delivery, auth and uptime. Alerts and escalation/SLIs TBD; include user-facing status separate from internal error.

<a id="section-97"></a>

## 097. Performance Requirements

NFR-002: no confirmed numerical SLOs. PROPOSED fast UI feedback, asynchronous long generation, responsive web, per-provider metrics. Orior 60–90s photo/1.5–2min reference/1–6min video only benchmark, not guaranteed.

<a id="section-98"></a>

## 098. Scalability

NFR-003 PROPOSED: horizontal workers, per-tenant quotas, backpressure, separate media/AI processing, scale via metrics. No regional shards required by ADR-010. Actual capacity and load test thresholds TBD.

<a id="section-99"></a>

## 099. Reliability & Recovery

NFR-004 PROPOSED: backups and tested restore, retry/reconciliation, failure isolation, partial publication status, transaction idempotency; RPO/RTO/SLA TBD. Provider downtime must not silently lose credit or duplicate external action.

<a id="part-8"></a>

# PART VIII — Internationalization

<a id="section-100"></a>

## 100. Multi-Domain Strategy

I18N-001 MUST: Single Global Platform (ADR-010): tezsot.uz local, tezsot.com international; one identity, database, infrastructure and codebase. Domains differ by locale, currency, payment/feature settings. Cross-domain auth and cookies securely handled (PROPOSED). No independent regional accounts or mandatory region DBs.

<a id="section-101"></a>

## 101. Localization Architecture

I18N-002 MUST: architecture supports UZ/RU/EN and adding languages; locale resources, provider language capabilities, AI text adaptation; user override. No claim all AI voices support UZ; QA with native speakers.

<a id="section-102"></a>

## 102. Language Management

PROPOSED language selection per UI, content and target channel; separate locale for a campaign; fallback marked rather than silent wrong language. Translation/AI output review.

<a id="section-103"></a>

## 103. Translation Management

PROPOSED resource keys and versioned translations, human review for UZ/RU/EN, plural/date/number formats, context-specific tone. Translation workflow and tooling TBD.

<a id="section-104"></a>

## 104. Regional Settings

PROPOSED centralized config: country, default locale/currency/timezone, payment adapters, legal docs, content policy, feature flags, provider limits; server validates configuration. Domain does not imply citizenship.

<a id="section-105"></a>

## 105. Currency Management

UZS local, international currency selection by region (USD/EUR candidates). PROPOSED integer minor units, currency code on every monetary record, explicit exchange-rate timestamp/source if conversion; credits distinct from money. Tax handling TBD.

<a id="section-106"></a>

## 106. Time Zone Management

I18N-003 PROPOSED: UTC stored instants + IANA zone for scheduling, show local time and explicit offsets; Tashkent example +05:00; handle DST and changes for other regions.

<a id="section-107"></a>

## 107. Regional Payment Systems

FR-307 confirmed capability; Click candidate from 1.md, actual provider(s), settlement, refund and commission model TBD. International adapters after agreements; no claim Stripe etc. already connected.

<a id="section-108"></a>

## 108. Regional Content Adaptation

FR-113/206: language, accent, scene, culture and channel conventions; validate facts and rights in target region, avoid stereotyping. Native-language QA for critical claims/voice.

<a id="section-109"></a>

## 109. Regional Legal Requirements

TBD: legal entity, contracts, consumer law, taxes, advertising, synthetic labeling, consent, data residency and cross-border processing, age policy, IP/licensing. ADR-010 single global DB is product decision, not legal certification; any legal incompatibility must be escalated, not silently change topology.

<a id="section-110"></a>

## 110. International SEO

PROPOSED locale-specific URLs, canonical/hreflang, localized metadata, sitemap, crawlable public pages; avoid duplicate domain content and indexing private assets. Strategy TBD.

<a id="part-9"></a>

# PART IX — Business Operations

<a id="section-111"></a>

## 111. Pricing & Subscription Model

ADR-008/030 Universal Credit Economy: free start, subscriptions with credits, purchases without subscription, topups, dynamic quotes, unified wallet apps/MCP. Commerce commissions and Enterprise retained. Free/Starter/Pro/Business/Enterprise, monthly/annual proposed labels; prices/quotas TBD. Orior/Snew prices reference only.


<a id="section-112"></a>

## 112. Billing

BR-001 MUST: distinguish subscription, credits, top-ups, commissions, ad budget, payment fees and taxes. PROPOSED subscription states, invoices, renewal/cancel, entitlement snapshots, regional currency and notices. Exact plan rules/rollover/refund terms TBD.

<a id="section-113"></a>

## 113. Payment Processing

PROPOSED signed provider callback, idempotent reconciliation, pending/paid/failed/refunded, webhook and order amount/currency checks. Never mark paid solely on browser redirect. Merchant of record, payout, chargeback and fiscalization TBD.

<a id="section-114"></a>

## 114. Credits & Usage Tracking

Unified personal wallet, separate credit sources, quote/reserve/capture once/release or refund technical failure/eligible cancellation. PROPOSED append-only grant/topup/reserve/capture/release/refund/expire ledger. No negative balance/double charge. Expiry/rollover/allocation/subjective dissatisfaction policy TBD. MCP spend cap and pricing config; no separate mandatory balance/competitor multiplier. AI credits, ad budget, fees, commissions separate.


<a id="section-115"></a>

## 115. Feature Entitlements

PROPOSED matrix per plan/region/workspace: enabled tools, quotas, models, concurrency, storage, API/MCP, social connections, autopilot; consistent server-side enforcement. Free credits, character/product limits, publishing price and account fee TBD.

<a id="section-116"></a>

## 116. Administration Panel

ADR-029 Universal Admin Platform: users/personal workspaces, tools/categories, templates/prompts/version/localization, AI providers/model mapping/fallback/quality/cost, jobs/queues/retries, plans/credits/payments/refunds, content/storage/moderation, ads/commerce integrations, MCP permissions/usage/limits, domains/regions, support, security/consent/audit, system health/config/backups. Compatible tools/templates/models configurable without new client release where supported; new capabilities may require code. Scoped admin roles, separation of duties, audited changes; no default unrestricted private media access. Detailed admin RBAC and UI TBD.


<a id="section-117"></a>

## 117. Customer Support

PROPOSED help center, localized support, generation/publishing error diagnostics, credit disputes, data export/deletion and escalation. Official TEZSOT support address/SLA TBD; competitor emails not TEZSOT contacts.

<a id="section-118"></a>

## 118. Internal Analytics

PROPOSED events: tool_opened, input_validated, quote_shown, job_queued/completed/failed, asset_approved/exported, offer_published, ad_submitted/active/rejected, publication_succeeded/partial, CTA clicked, lead_created, order_created/confirmed/paid, booking_requested/confirmed/canceled, refund, subscription. Distinguish verified/draft/demo/unknown; dedup, offer/creative/campaign linkage when available, privacy. Exact schema TBD.


<a id="section-119"></a>

## 119. Product Metrics & KPIs

Sales-oriented metrics: confirmed orders, verified paid orders, qualified leads and confirmed bookings with source/period. Original 1.md monthly sellers with ≥1 verified sale is a candidate North Star; extend to services and define exact event with approval. First input, accepted asset, time to create/publish, engagement — activation/proxies, not sales. Accepted/completed, net credits/accepted, time to launch promotion, GMV, revenue, gross profit (price−cost; margin=(price−cost)/price×100 for price>0), CAC/CPL, retention, ROAS when reliable. Ad spend/fees/tax/delivery separate. No numeric targets/guaranteed uplift. Missing data ≠ zero.


<a id="part-10"></a>

# PART X — Product Delivery

<a id="section-120"></a>

## 120. MVP Scope

All 16 MOD-001–016 + 48 FR-101–114/201–216/301–318 remain commercial MVP. Goods and service flagship paths must be accepted end-to-end; creative-only release is not approved commercial MVP. 78 target tools; exact release assignment of additional catalog-only features TBD, no prior FR removal. Six surfaces/MCP approved target; launch sequence not approved. Scope ≠ implementation. Integration blockers escalate, not silently reduce scope.


<a id="section-121"></a>

## 121. Pilot Launch in Uzbekistan

PROPOSED controlled pilot: SMB interviews, approved goods/services, local UZ/RU voice QA, consent, permitted payments/ads, offer → ad → order/booking and verified payment, credits/economics, support/legal. Separate direct tool acceptance. Demonstrate only verified features as live; mark target/demo. Production briefs do not certify implementation.


<a id="section-122"></a>

## 122. Product Development Phases

PROPOSED phases: 0 reconcile docs and actual UI/repo; 1 identity/personal folders/credits/Gateway + photo/editor/templates; 2 characters/video/voice/UGC/scripts/brand; 3 planner/agent/publishing; 4 ads/commerce/analytics including flagship conversion; 5 end-to-end commercial MVP gates and global readiness. Phases 1–4 within MVP, no deferral. Client/MCP sequencing later approval, no dates.


<a id="section-123"></a>

## 123. Product Roadmap

Approved target: Web/PWA/iOS/Android/Telegram Mini App/Bot + MCP; timing TBD. 78 catalog tools, all original MVP FR preserved. Future candidates: community, marketplace/reaction pack, advanced team workflows, more provider/region coverage, public developer API/SDK. 21 promotional Reels, 21 reusable UGC demos and 90-day SMM are separate production workstreams, not live features or extra release quotas.


<a id="section-124"></a>

## 124. Global Launch Readiness

Check regional legal/payments/currency, language, provider and publishing access, consent/retention, customer support, SEO, reliability; single global account and domain switching. If any market mandates incompatible storage rules, escalate before market activation.

<a id="section-125"></a>

## 125. Functional Requirements Registry

CONFIRMED MUST: FR-001–016 (module-level) and FR-101–114, FR-201–216, FR-301–318 (approved subcapabilities). Module cards below use shared actor/validation/error/security/acceptance rules, plus specific details. Each module has unique ID, purpose (name + input/output), role (SMB authorized operator), business logic/main flow, alternatives/exceptions/validation (third/fourth fields), dependencies, acceptance, source. UI common states §66, security §93–94, priorities ADR-004; detailed per-module roles, exact limits and API contracts TBD.

### MOD-001 — AI Product Photography (FR-001)

**Status:** CONFIRMED scope / implementation TBD. **Actor:** personal owner / scoped authorized actor per §30. **Goal / input / output:** Фото/товар, пресет или prompt, бренд, формат → проверяемые предметные, lifestyle, баннерные кадры.

**Behavior / main and alternative flows:** Выбор SKU/фото, стиль, quote, генерация вариантов, проверка этикетки, масштаба, цвета, формы, состава; batch по каталогу; сохранение результата. Не подменять товар и не обещать свойства.

**Validation / exceptions / UI:** Без исходника генерация product-specific недоступна; невалидный файл, недостаток кредитов, отказ модерации, неудача провайдера; исправление/новый вариант. Common UI §66; consent and authorization §93–94.

**Dependencies and integrations:** Catalog, Brand Kit, Templates, AI Gateway, Media Library. Specific provider contracts TBD.

**Acceptance AC-001 (PROPOSED test):** Утверждённый кадр сопоставим с исходником; отказ не выдаётся за успех; стоимость до запуска.

**Source:** 1 §7; 3 §§2–6; 4,6; ADR-004. **Open questions:** exact limits, permissions and production integration readiness TBD.

### MOD-002 — AI Image Editor (FR-002)

**Status:** CONFIRMED scope / implementation TBD. **Actor:** personal owner / scoped authorized actor per §30. **Goal / input / output:** Исходное изображение + маска/инструкция/референс → новая версия.

**Behavior / main and alternative flows:** Замена фона, объектов, реквизита, перенос позы, локальное изменение одежды/цвета; сохранить неизменяемые области и исходник; references с ролями.

**Validation / exceptions / UI:** Несовместимость режима edit и character ID проверяется по capabilities; ошибки формата и прав; отмена не удаляет оригинал. Common UI §66; consent and authorization §93–94.

**Dependencies and integrations:** Photography, Character, Media, AI Gateway. Specific provider contracts TBD.

**Acceptance AC-002 (PROPOSED test):** Редактирование создаёт новую версию, изменение видно в предпросмотре.

**Source:** 2 §4; 3 §§3–4; ADR-004. **Open questions:** exact limits, permissions and production integration readiness TBD.

### MOD-003 — AI Video Studio (FR-003)

**Status:** CONFIRMED scope / implementation TBD. **Actor:** personal owner / scoped authorized actor per §30. **Goal / input / output:** Prompt, стартовый кадр, motion reference, модель/длительность/разрешение → клип.

**Behavior / main and alternative flows:** Text-to-video, image-to-video, character/product-to-video, motion control, естественное движение; выбор/утверждение стартового кадра; сцены и монтаж для длинной истории.

**Validation / exceptions / UI:** Валидация совместимости аудио, длительности, reference count; статус очереди, сбой/повтор, проверка движения в начале/середине/конце. Common UI §66; consent and authorization §93–94.

**Dependencies and integrations:** Image, Voice, Character, Media, Gateway. Specific provider contracts TBD.

**Acceptance AC-003 (PROPOSED test):** Полученный клип соответствует допустимому профилю; лицо и товар проверены.

**Source:** 2 §5; 5 §3; 7 §3; 3 §4; ADR-004. **Open questions:** exact limits, permissions and production integration readiness TBD.

### MOD-004 — AI UGC Studio (FR-004)

**Status:** CONFIRMED scope / implementation TBD. **Actor:** personal owner / scoped authorized actor per §30. **Goal / input / output:** Персонаж, товар/услуга, сценарий, референсы → UGC фото/видео.

**Behavior / main and alternative flows:** Talking head, showcase, распаковка, реакция, lifestyle/fashion/dance, диалоги, серии, цифровой амбассадор; disclosure синтетической природы; UGC Kit как PROPOSED.

**Validation / exceptions / UI:** Согласие на лицо/голос; недопустимые ложные отзывы; отсутствие права, некорректная речь/руки/логотип — блок выпуска. Common UI §66; consent and authorization §93–94.

**Dependencies and integrations:** Character, Voice, Script, Video, Catalog. Specific provider contracts TBD.

**Acceptance AC-004 (PROPOSED test):** Утверждение версии и маркировки; вымышленный герой не представлен реальным покупателем.

**Source:** 2 §§1–7,10; 5 §7; 7; ADR-004. **Open questions:** exact limits, permissions and production integration readiness TBD.

### MOD-005 — AI Character Studio (FR-005)

**Status:** CONFIRMED scope / implementation TBD. **Actor:** personal owner / scoped authorized actor per §30. **Goal / input / output:** Текст, пресет или разрешённые портреты → reusable Character и Voice references.

**Behavior / main and alternative flows:** Библиотека, создание и сохранение профиля, face/hair/eyes/style/jewelry consistency; одноразовый character_image либо persistent character_id (пример референса, не контракт TEZSOT); варианты поз; связь с брендом и кампаниями.

**Validation / exceptions / UI:** Проверка прав и возраста; смешанные лица, нечёткие портреты, отзыв согласия; удаление требует проверки зависимостей. Common UI §66; consent and authorization §93–94.

**Dependencies and integrations:** Consent, Brand, Voice, Media. Specific provider contracts TBD.

**Acceptance AC-005 (PROPOSED test):** Герой узнаваем при разных ракурсах/свете; сохранённое и одноразовое использование различимы.

**Source:** 2 §§3–5,10–11; 5,7; ADR-004. **Open questions:** exact limits, permissions and production integration readiness TBD.

### MOD-006 — AI Script Writer (FR-006)

**Status:** CONFIRMED scope / implementation TBD. **Actor:** personal owner / scoped authorized actor per §30. **Goal / input / output:** Brief, цель, язык, товар, аудитория → идеи/сценарий/copy.

**Behavior / main and alternative flows:** Hook, сюжет, реплики, shot list, CTA, тексты, хештеги; версии; отделять проверенные факты от creative suggestions.

**Validation / exceptions / UI:** Не выдумывать свойства/отзывы; локализация и ручная правка; moderation отказ. Common UI §66; consent and authorization §93–94.

**Dependencies and integrations:** Brand, Catalog, UGC, Planner. Specific provider contracts TBD.

**Acceptance AC-006 (PROPOSED test):** Пользователь может отредактировать и утвердить сценарий; факты прослеживаются.

**Source:** 1 §§11,14; 2 §§2,6; 3 §4; ADR-006; ADR-004. **Open questions:** exact limits, permissions and production integration readiness TBD.

### MOD-007 — AI Voice & Lip Sync (FR-007)

**Status:** CONFIRMED scope / implementation TBD. **Actor:** personal owner / scoped authorized actor per §30. **Goal / input / output:** Разрешённый голос/текст/аудио/персонаж → речь и синхронизированный клип.

**Behavior / main and alternative flows:** Каталог голосов, language/accent/sample, persistent voice, consent-based cloning, narration audio, lipsync; тест узбекских имён и топонимов с носителем.

**Validation / exceptions / UI:** Нет согласия — отказ; неподдерживаемый язык или модель — явное ограничение; нет гарантии точного произношения. Common UI §66; consent and authorization §93–94.

**Dependencies and integrations:** Character, Video, Consent, Media. Specific provider contracts TBD.

**Acceptance AC-007 (PROPOSED test):** Проверка речи и губ до выпуска; отзыв согласия блокирует новые использования.

**Source:** 2 §§5,10–11; 5,7; ADR-005; ADR-004. **Open questions:** exact limits, permissions and production integration readiness TBD.

### MOD-008 — Brand Kit (FR-008)

**Status:** CONFIRMED scope / implementation TBD. **Actor:** personal owner / scoped authorized actor per §30. **Goal / input / output:** Опциональные бизнес-данные, сайт/каталог, палитра, тон, референсы → brand context.

**Behavior / main and alternative flows:** Извлечение и редактирование подтверждённых данных; разные бренды изолированы; применение контекста по выбору; история решений и стилей; не требовать onboarding.

**Validation / exceptions / UI:** Нет профиля — tool first остаётся доступным; недоступный URL, неподтверждённые данные, конфликт стилей. Common UI §66; consent and authorization §93–94.

**Dependencies and integrations:** Catalog, Templates, Agent. Specific provider contracts TBD.

**Acceptance AC-008 (PROPOSED test):** Генерация без Brand Kit возможна; при его выборе используется соответствующая версия.

**Source:** 3 §§3,7; 4,6; ADR-003; ADR-004. **Open questions:** exact limits, permissions and production integration readiness TBD.

### MOD-009 — Media Library (FR-009)

**Status:** CONFIRMED scope / implementation TBD. **Actor:** personal owner / scoped authorized actor per §30. **Goal / input / output:** Загрузки, генерации, проекты и метаданные → каталог и export.

**Behavior / main and alternative flows:** Папки, проекты, категории, поиск/фильтр, исходники, результаты, версии, статус/ошибка/стоимость; загрузка и повторное использование; download; удаление с явными последствиями.

**Validation / exceptions / UI:** Неподдерживаемый файл, отсутствие доступа, зависимые объекты; публикации и выгрузки не исчезают автоматически. Common UI §66; consent and authorization §93–94.

**Dependencies and integrations:** Storage, все studios, Publishing. Specific provider contracts TBD.

**Acceptance AC-009 (PROPOSED test):** Материал с другого workspace недоступен; удаление имеет ясную область действия.

**Source:** 2 §§3,9–10; 3 §§3,9; ADR-004. **Open questions:** exact limits, permissions and production integration readiness TBD.

### MOD-010 — Content Templates (FR-010)

**Status:** CONFIRMED scope / implementation TBD. **Actor:** personal owner / scoped authorized actor per §30. **Goal / input / output:** Категория/формат/стиль → переиспользуемый бриф.

**Behavior / main and alternative flows:** Кураторские пресеты света, камеры, материалов, моделей, ограничений; One-Click UX, готовые демонстрации; optional prompt/Combine — кандидаты; отраслевые фильтры; UGC hooks; галерея — отдельная opt-in функция PROPOSED.

**Validation / exceptions / UI:** Неподходящий SKU, конфликт стилей, отсутствие исходника; запрет чужого контента без прав. Common UI §66; consent and authorization §93–94.

**Dependencies and integrations:** Photography, UGC, Brand, Media. Specific provider contracts TBD.

**Acceptance AC-010 (PROPOSED test):** Стиль — инструкция, не простой фильтр; пользователь может уточнить результат.

**Source:** 3 §§2–6; 4,6; 2 §7; ADR-004. **Open questions:** exact limits, permissions and production integration readiness TBD.

### MOD-011 — Content Planner (FR-011)

**Status:** CONFIRMED scope / implementation TBD. **Actor:** personal owner / scoped authorized actor per §30. **Goal / input / output:** Цели, кампании, материалы, timezone → календарь и черновики.

**Behavior / main and alternative flows:** Неделя/месяц/квартал; идеи, captions, хештеги, версии, назначение площадок и даты; локализация.

**Validation / exceptions / UI:** План не означает публикацию; конфликт времени, отсутствие актива/аккаунта, отозванное разрешение. Common UI §66; consent and authorization §93–94.

**Dependencies and integrations:** Script, Publishing, Agent. Specific provider contracts TBD.

**Acceptance AC-011 (PROPOSED test):** Из календаря можно открыть материал и статус; просроченное действие не отправляется скрыто.

**Source:** 2 §6; 3 §3; ADR-006; ADR-004. **Open questions:** exact limits, permissions and production integration readiness TBD.

### MOD-012 — Social Publishing (FR-012)

**Status:** CONFIRMED scope / implementation TBD. **Actor:** personal owner / scoped authorized actor per §30. **Goal / input / output:** Утверждённая версия, разрешённый аккаунт, caption, media, schedule → per-channel delivery.

**Behavior / main and alternative flows:** Direct/scheduled, адаптация под API, локальное время, маркировка, публикация изображения/карусели/видео; независимые статусы и ссылки; retry только failed destinations.

**Validation / exceptions / UI:** Нет разрешения/тарифного доступа/формат не принят; токен отозван; частичный успех; cancel до отправки. Common UI §66; consent and authorization §93–94.

**Dependencies and integrations:** Planner, Media, Credits, Social adapter. Specific provider contracts TBD.

**Acceptance AC-012 (PROPOSED test):** Успешное направление не повторяется при retry; пользователь видит источник ошибки.

**Source:** 2 §§6,8–10; 3 §7; ADR-006; ADR-004. **Open questions:** exact limits, permissions and production integration readiness TBD.

### MOD-013 — AI Creative Agent (FR-013)

**Status:** CONFIRMED scope / implementation TBD. **Actor:** personal owner / scoped authorized actor per §30. **Goal / input / output:** Brief, опциональный бренд/каталог/календарь, сигналы аналитики → идеи, drafts, задачи.

**Behavior / main and alternative flows:** One-Click, рекомендации, варианты, batch, Board (candidate); Autopilot в пределах FR-212; разрешённый автозапуск только в пределах политики.

**Validation / exceptions / UI:** Без данных не выдумывать статистику; нет прав/бюджета — остановка; нельзя публиковать за пределами полномочий. Common UI §66; consent and authorization §93–94.

**Dependencies and integrations:** Все creative modules, Planner, Analytics, Billing. Specific provider contracts TBD.

**Acceptance AC-013 (PROPOSED test):** Показывает причину рекомендации, цену и доступные действия; соблюдает grant.

**Source:** 3 §3; 4,6; 2 §9; ADR-006; ADR-004. **Open questions:** exact limits, permissions and production integration readiness TBD.

### MOD-014 — AI Ads Manager (FR-014)

**Status:** CONFIRMED scope / implementation TBD. **Actor:** personal owner / scoped authorized actor per §30. **Goal / input / output:** Утверждённые креативы, рекламный аккаунт, цели, бюджет → кампания и статистика.

**Behavior / main and alternative flows:** Meta и другие разрешённые платформы; campaign builder, лимиты, approval, A/B тесты, conversion tracking и optimization; рекламные расходы отдельно.

**Validation / exceptions / UI:** Отсутствует подключение/разрешение, отклонение объявления, превышение бюджета, partial delivery; нет гарантии ROAS. Common UI §66; consent and authorization §93–94.

**Dependencies and integrations:** Social, Commerce, Analytics, Billing. Specific provider contracts TBD.

**Acceptance AC-014 (PROPOSED test):** Без утверждённого бюджета или политики запуск невозможен; отчёт различает ad spend и комиссии.

**Source:** 1 §§7–9,14; ADR-007; ADR-004. **Open questions:** exact limits, permissions and production integration readiness TBD.

### MOD-015 — Commerce & Checkout (FR-015)

**Status:** CONFIRMED scope / implementation TBD. **Actor:** personal owner / scoped authorized actor per §30. **Goal / input / output:** Товар/услуга, цена, наличие, страница, заказ/заявка → подтверждённая транзакция или booking.

**Behavior / main and alternative flows:** Каталог/импорт, AI editor, landing, storefront, checkout, payment, orders, leads, booking; маржа и себестоимость; цены и доступность проверяет продавец.

**Validation / exceptions / UI:** URL без импорта, недостоверные данные, out of stock, неудача/дублирование оплаты, возврат, конфликты слотов; не принимать browser redirect за доказательство оплаты. Common UI §66; consent and authorization §93–94.

**Dependencies and integrations:** Catalog, Payments, Ads, Analytics. Specific provider contracts TBD.

**Acceptance AC-015 (PROPOSED test):** Успешная оплата определяется проверенным событием; услуга не требует физического SKU.

**Source:** 1 §§6–9,13; ADR-007; ADR-004. **Open questions:** exact limits, permissions and production integration readiness TBD.

### MOD-016 — Content Analytics (FR-016)

**Status:** CONFIRMED scope / implementation TBD. **Actor:** personal owner / scoped authorized actor per §30. **Goal / input / output:** События платформы, каналов, заказов и затрат → метрики/отчёты.

**Behavior / main and alternative flows:** Охваты, вовлечённость, acceptance rate, credits per accepted asset, продажи, экономика, attribution, A/B, AI reports; источник/период/пробелы данных.

**Validation / exceptions / UI:** Отсутствие данных не равно нулю; несовместимые периоды, дубли событий, неполная атрибуция; не обещать причинный эффект. Common UI §66; consent and authorization §93–94.

**Dependencies and integrations:** All modules, Events, Ads, Commerce. Specific provider contracts TBD.

**Acceptance AC-016 (PROPOSED test):** Расчёты воспроизводимы; данные источников и границы атрибуции видимы.

**Source:** 1 §12; 2 §11; 3 §10; ADR-006/007; ADR-004. **Open questions:** exact limits, permissions and production integration readiness TBD.

F.2/F.4 supplement, not replace, FR-001–016 and 48 approved subcapabilities. In module cards actor means personal owner or scoped authorized actor, not mandatory team member. One-Click/template rules apply to generation; textual input/edit controls preserved. MOD-014/015/016 implement flagship journey together.


<a id="section-126"></a>

## 126. Non-Functional Requirements Registry

NFR-001 accessibility; NFR-002 performance; NFR-003 scaling; NFR-004 recovery. SEC-001 permissions, SEC-002 isolation, SEC-003 consent/moderation. AI-001 capabilities, AI-002 lifecycle, AI-003 retry, AI-004 QA. DATA-001 domain model; INT-001 API; I18N-001 global, I18N-002 language, I18N-003 timezone; UX-001 Tool First, UX-002 states; BR-001 financial separation. All statuses as in defining sections; numeric targets TBD.

<a id="section-127"></a>

## 127. Acceptance Criteria

Module-specific AC-001–016 §125. PROPOSED cross-cutting Given/When/Then:

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-101 | No Brand Kit | Open photo tool | Can enter required photo and configure without creating brand |
| AC-102 | Valid input and quote | Confirm twice with same operation key | One reservation/job, no duplicate charge |
| AC-103 | Provider technical failure | Job terminal failed | Release/refund and show error; no false success |
| AC-104 | Two destinations, one success | Retry failed | Successful destination untouched; result and links distinct |
| AC-105 | Consent revoked | Request new clone/generation | Denied; existing asset handling follows policy |
| AC-106 | Paid ad without approved budget | Attempt launch | Denied and no external spend |
| AC-107 | Unverified payment callback | Checkout returns | Order not marked paid |
| AC-108 | UZ user on .uz with global identity | Open .com | Same authorized account/data; locale settings can differ |
| AC-109 | Workspace A user | Request B asset | Denied without leakage |
| AC-110 | Provider lacks requested format | Configure job | Unsupported choice blocked before charge |
| AC-111 | Unknown sales data | Open report | Unavailable with source/period, not fabricated zero |

F.2/F.4 acceptance for all 14 additional ADRs and full journey; F.3 has proposed tool-specific checks. FR-210 owner version approval, not obligatory team role.


<a id="section-128"></a>

## 128. Testing Strategy

PROPOSED unit/domain rules, API contracts, provider mocks, integration sandboxes, end-to-end, mobile devices, accessibility, load, failure/retry, security/tenant isolation, backup restore, consent deletion, local-language review. Pilot compare accepted ratio, cost, accuracy, time, publishing delivery. Do not claim commercial readiness from browser CI alone.

<a id="section-129"></a>

## 129. Risks & Dependencies

Provider API and costs change; approvals/permissions and payment agreements not guaranteed; identity drift, incorrect SKU/claims, Uzbek lip sync, consent misuse, data residency, partial delivery, attribution, broad 16-module MVP, insufficient capacity. Mitigate with staged delivery, human review, config/capabilities, legal gates, budget limits. Owners/dates TBD.

<a id="section-130"></a>

## 130. Open Questions & Conflict Register

| ID | Question |
| --- | --- |
| TBD-001 | Brand tokens, legal entity, support contact; main slogan confirmed §11 |
| TBD-002 | Exact plan prices, free grants, quotas, expiry, rollover, commissions, ad fees |
| TBD-003 | AI providers/contracts, model capabilities, languages, cost, safety |
| TBD-004 | Social/shop/ad integration permissions, destination capabilities |
| TBD-005 | Payment provider, settlement, refund, tax and legal agreements |
| TBD-006 | Personal Workspace limits, MCP scopes and admin RBAC; team roles future candidate |
| TBD-007 | Consent evidence and withdrawal, age policy, licenses, data retention/residency |
| TBD-008 | Service boundaries, broker, deployment, versions, schemas and API contracts |
| TBD-009 | Performance SLOs, availability, RPO/RTO, security acceptance |
| TBD-010 | Sales-oriented exact North Star event, pilot metrics, targets, attribution windows |
| TBD-011 | Commercial launch dates, team and budget; country rollout order |
| TBD-012 | Exact media formats, size limits, scheduling lead time, export and editing features |
| TBD-013 | Autopilot authorization policies and approval/revocation UI |
| TBD-014 | UGC Kit/community availability, moderation and access licensing |
| TBD-015 | Six surfaces and MCP release timing, cross-domain auth; public API future candidate |
| TBD-016 | Actual UI upload/reference audit, final IA, screens, tokens and motion |
| TBD-017 | Additional catalog-only tools release allocation and detailed functional specs |
| TBD-018 | Channel CTA/native checkout availability, offer link policy, booking/fulfillment terms |

| ID | Source conflict / distinction | Disposition |
| --- | --- | --- |
| CONFLICT-001 | 1.md commerce-first vs task/ADR-001 | Superseded v2.0: AI Commerce Platform; content/UGC core; complete commerce loop central, direct tools independent. |
| CONFLICT-002 | 1.md sequential product journey vs ADR-003 | Resolved: Tool First; full commercial path supported but never forced for separate tools. |
| CONFLICT-003 | 1.md first-product commission/subscription vs ADR-008 | Resolved model level: hybrid; exact first-product offer TBD. |
| CONFLICT-004 | 2/5/7.md 5 API networks vs 6 marketing channels incl. Snapchat | Unresolved benchmark scope; capability check per channel. |
| CONFLICT-005 | 2.md 11 video variants vs 5/7.md 7 engines | Unresolved provider vs variant taxonomy; registry dynamic. |
| CONFLICT-006 | 2.md Free web no included credits vs iOS 3/month and 5.md basic access | Unresolved channel-specific benchmark; TEZSOT free allowance TBD. |
| CONFLICT-007 | 2.md web vs API concurrency and prices; 5/7.md generic same limits/up to 2× | Resolved interpretation: different surfaces; exact TEZSOT policy TBD. |
| CONFLICT-008 | 2.md UGC Kit €39 recurring subscription vs 7.md lifetime access wording | Keep access duration distinct from recurring billing; TEZSOT offer TBD. |
| CONFLICT-009 | 3.md annual prices vs 4/6.md two months free claim | Benchmark arithmetic mismatch: $372/$948 vs $350/$990; do not import prices. |
| CONFLICT-010 | 3.md Starter video estimate vs video separately listed Pro | Unresolved benchmark entitlement; no TEZSOT inference. |
| CONFLICT-011 | 3.md 4K six credits vs 2K ten in single preset | Unresolved preview anomaly, not actual debit; quote engine required. |
| CONFLICT-012 | 4/6.md Shopify examples vs 3.md verified Nuvemshop mention only | Unresolved integration support; verify official APIs. |
| CONFLICT-013 | 4/6/5/7.md broad IP/GDPR claims vs 2/3.md qualified rights/draft terms | Do not adopt as legal guarantees; counsel review. |
| CONFLICT-014 | 1.md prototype Next.js/React/TS vs ADR-009 Laravel/PostgreSQL hybrid | Resolved future architecture, old implementation history preserved. |
| CONFLICT-015 | 1.md planned commerce/AI status vs ADR-004 includes all 16 in MVP | Resolved: scope approved, implementation not verified. |
| CONFLICT-016 | Regional data requirements in task vs ADR-010 single global DB | Potential legal conflict; do not invent requirement, assess markets before activation. |
| CONFLICT-017 | 3.md Snew 14 categories, 9 campaign categories, 8 filters; 4/6 lists differ | Different taxonomies, preserve all; TEZSOT 8-category / 78-tool catalog approved; external taxonomies reference only. |
| CONFLICT-018 | 2/7.md claims free character vs 2.md API catalog character 2 credits | Separate own-photo creation from paid catalog action; TEZSOT costs TBD. |

F.5 supersession matrix governs conflicts. Navigation and token details pending UI upload. Release allocation of new catalog-only tools, MCP and 6 client surfaces, exact sales KPI, channel-specific checkout, provider/financial/legal contracts TBD. No implied removal of prior MVP capabilities.


<a id="section-131"></a>

## 131. Architecture Decision Register

| ID | Status | Decision | Meaning |
| --- | --- | --- | --- |
| ADR-001 | CONFIRMED / refined v2.0 | AI Commerce Platform; AI Business Content & UGC core | Content → Advertising → Commerce → Analytics — центральная ценность; Tool First сохраняется. |
| ADR-002 | CONFIRMED | SMB First | Малый и средний бизнес, включая продавцов товаров и поставщиков услуг. |
| ADR-003 | CONFIRMED | Tool First | Прямой выбор инструмента; профиль бизнеса не обязателен для старта. |
| ADR-004 | CONFIRMED | MVP: 16 modules | Все 16 согласованных модулей входят в scope первого коммерческого запуска. |
| ADR-005 | CONFIRMED | Character & UGC | 14 утверждённых возможностей, см. FR-101–114. |
| ADR-006 | CONFIRMED | Content Automation | 16 утверждённых возможностей, см. FR-201–216. |
| ADR-007 | CONFIRMED | Commerce & Ads | 18 утверждённых возможностей, см. FR-301–318. |
| ADR-008 | CONFIRMED | Hybrid Monetization | Freemium, подписки, кредиты, пакеты, комиссии, корпоративные тарифы. |
| ADR-009 | CONFIRMED | Hybrid Architecture | Laravel + PostgreSQL modular monolith и микросервисы; конкретные границы PROPOSED. |
| ADR-010 | CONFIRMED | Single Global Platform | Единые аккаунты, база и инфраструктура; два домена с региональными настройками. Не региональные независимые инстансы. |
| ADR-018 | CONFIRMED | Hybrid Creative Experience | Independent tools, studio, optional projects, personal space; §25,54,60 |
| ADR-019 | CONFIRMED | 78-tool catalog | 78 named tools, 8 categories; no implicit MVP reduction or automatic launch quota; §27,120,F.3 |
| ADR-020 | CONFIRMED | Navigation by UI references | Defer final navigation/IA until uploaded UI audited; §58,62 |
| ADR-021 | CONFIRMED | One-Click Generation | Minimal input, automatic model and params, visible cost before launch; §36,54,74 |
| ADR-022 | CONFIRMED | Template-Based Production | Ready reusable demo and personalized template output; §37,45,72 |
| ADR-023 | CONFIRMED | Hybrid AI Gateway | Automatic routing, mapping and compatible fallback, admin cost/quality; §68,69,76 |
| ADR-024 | CONFIRMED | Personal Workspace | Owner's personal resources, no mandatory business/team workspace; §30,32,85 |
| ADR-025 | CONFIRMED | Folder-Based Library | User-controlled folders/projects/categories, compatible asset reuse; §48,60 |
| ADR-026 | CONFIRMED | Apple Minimalism | Approved visual direction, exact tokens/UI deferred; §61,62,65 |
| ADR-027 | CONFIRMED | Universal Application Ecosystem | Web, PWA, iOS, Android, Telegram Mini App and Bot; common backend/account/wallet/library; §63,81,123 |
| ADR-028 | CONFIRMED | MCP First | External MCP priority; internal API retained; public API/SDK not priority; §88,93 |
| ADR-029 | CONFIRMED | Universal Admin Platform | Central product, templates, gateway, finance, content, integrations, regional safety and ops admin; §116 |
| ADR-030 | CONFIRMED | Universal Credit Economy | Free start, subscription, buy credits without subscription, topup, dynamic quotes, unified wallet; §24,111,114 |
| ADR-031 | CONFIRMED | Adaptive Global Trust & Safety | Consent, moderation, privacy, identity, regional policies, finance/agent control, review/appeal; §78,93,94,109 |

Source: 24 founder decisions (22.12.2026). 10 original + 14 additional. Later explicit mission clarification refines ADR-001; not an invented 25th decision. ADR-011–017 remain PROPOSED in D.2. Technical details remain proposed/TBD.

<a id="section-132"></a>

## 132. Source Traceability Matrix

B — baseline requirements; C — 64 semantic groups; D — 48 subcapability acceptance and proposed contracts; E — historical audit v1.1 with 108 source ranges; F — current ADR-018–031, ADR-001 refinement, 78 tools and acceptance/traceability. Exact evidence and semantic coverage are distinct. F resolves superseded statements without deleting original evidence.


<a id="section-133"></a>

## 133. Legacy Product Mapping

1.md — original commerce-first TEZSOT concept restored as central value, extended to services. 2/5/7.md — Orior AI reference; 3/4/6.md — Snew reference. Only TEZSOT active brand. External names/URLs preserved as evidence, no acquisition or ownership claim. Historical amediateam/demo not proof current repo implementation. Marketing product.md v2.0 from conversation is additional brief, not replacement specification.


<a id="section-134"></a>

## 134. Glossary

UGC: стилистика пользовательского контента; SKU: товарный вариант; Brand Kit: контекст бренда; Board: доска; AI Gateway: адаптеры и routing; MCP: Model Context Protocol; Quote: предварительная стоимость; Idempotency: повтор без дублированного эффекта; GMV: валовый оборот; ROAS: доход относительно ad spend; ADR: решение; FR/NFR/BR/UX/AI/SEC/INT/DATA/I18N/AC: категории требований; TBD: не определено.

<a id="appendix-a"></a>

# Appendix A — Evidence archive grouped by topic (NON-NORMATIVE)

Ниже исходные разделы сохранены полностью как evidence, распределённые по темам, а не как семь последовательно скопированных документов. Текст в блоках цитат — исходный материал; прежние названия, API, тарифы, даты, внешние ссылки, маркетинговые claims и примеры не являются утверждёнными требованиями TEZSOT. Повторы сохранены здесь только для аудита и проверки Zero Information Loss; канонические правила находятся в PART I–X. Заголовки внутри цитат не образуют нормативных разделов. Для воспроизведения исходника отсортировать блоки каждого файла по строкам и соединить через LF; служебные префиксы цитат не относятся к источнику.

## Foundation, market & positioning

<a id="src-1-001"></a>

### SRC-1-001 — TEZSOT — About the Product

Источник: [1.md L1–L12](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/1.md#L1-L12) · mapped to §01–13 · status: historical/reference evidence.

> # TEZSOT — About the Product
> 
> **Marketing & Brand Brief · V1.0**  
> **Рынок запуска:** Узбекистан · Uzbekistan First  
> **Языки:** O‘zbekcha / Русский  
> **Дата:** 17 декабря 2026 года  
> **Назначение:** единая база знаний для маркетологов, SMM, PR, креативной команды, продаж и партнёрств.
> 
> > Документ описывает концепцию продукта и направление развития. TEZSOT находится на стадии интерактивного MVP-прототипа. Запланированные интеграции, гипотезы монетизации и маркетинговые обещания не следует выдавать за уже работающие возможности.
> 
> ---
> 

<a id="src-1-003"></a>

### SRC-1-003 — 02. Проблема рынка

Источник: [1.md L27–L42](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/1.md#L27-L42) · mapped to §03–24,43 · status: historical/reference evidence.

> ## 02. Проблема рынка
> 
> Сегодня продавцу часто необходимо отдельно:
> 
> - фотографировать товар, писать описание, организовывать фотосъёмку или искать дизайнера;
> - создавать рекламные креативы, видео и тексты;
> - настраивать сайт, карточку товара или ссылку на покупку;
> - вести переписки в Instagram и Telegram;
> - подключать оплату и проверять поступления;
> - разбираться в рекламных кабинетах, бюджетах и аудиториях;
> - связывать расходы на рекламу с реальными заказами.
> 
> В результате между намерением продать товар и фактическим запуском продаж возникает много ручной работы, расходов и технических барьеров.
> 
> TEZSOT должен уменьшать именно эту сложность. Скорость — не гарантия немедленной продажи, а сокращение времени и количества действий, необходимых для начала продвижения.
> 

<a id="src-1-004"></a>

### SRC-1-004 — 03. Целевая аудитория (ICP)

Источник: [1.md L43–L58](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/1.md#L43-L58) · mapped to §03–24,43 · status: historical/reference evidence.

> ## 03. Целевая аудитория (ICP)
> 
> | Сегмент | Контекст | Основная потребность | Первый оффер для проверки |
> |---|---|---|---|
> | Instagram / Telegram sellers | Уже продают через социальные сети и переписки | Быстро подготовить товар и оформить покупку | Первый товар без подписки |
> | Малые магазины и бутики | Регулярно меняют ассортимент, ограниченная команда | Упростить создание контента и продвижение | Один сценарий от фото до продажи |
> | Начинающие предприниматели | Есть товар, но нет сайта и рекламного опыта | Начать продавать без сложной настройки | Добавьте первый товар |
> | Производители и домашний бизнес | Небольшие партии, самостоятельный маркетинг | Получить презентабельную страницу товара и контент | Покажите товар покупателям |
> | Marketplace-продавцы | Есть карточки и товарные фотографии | Тестировать дополнительные прямые каналы продаж | Добавление товара из существующего источника |
> 
> **Приоритет для первого пилота:** небольшие магазины и активные продавцы Instagram/Telegram, у которых уже есть товар, цена, фотографии и реальная потребность в продажах. Сегменты и офферы — рабочие гипотезы, которые необходимо подтверждать интервью и поведением пользователей.
> 
> **Лицо, принимающее решение:** собственник, самозанятый продавец или руководитель небольшого магазина. Он ценит простоту, контроль расходов, понятный результат и возможность начать без большой команды.
> 
> **Не основной ICP на старте:** крупные сети со сложной ERP-интеграцией, агентства с многоуровневыми рекламными процессами, а также продавцы, для которых продукт или рекламные материалы нарушают правила платформ и применимое законодательство.
> 

<a id="src-1-005"></a>

### SRC-1-005 — 04. Jobs To Be Done

Источник: [1.md L59–L72](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/1.md#L59-L72) · mapped to §03–24,43 · status: historical/reference evidence.

> ## 04. Jobs To Be Done
> 
> **Главный JTBD:** когда у меня появляется товар, который нужно продать, я хочу быстро подготовить его к онлайн-продаже и получить понятный способ продвижения и оплаты, чтобы не собирать весь процесс из нескольких сервисов.
> 
> Функциональные задачи: добавить товар, оформить его, подготовить контент, дать покупателю ссылку, принять оплату, понять эффективность продвижения.
> 
> Эмоциональные задачи: не бояться сложных настроек, чувствовать контроль над бюджетом, не терять время на координацию исполнителей.
> 
> Социальные задачи: выглядеть профессионально в глазах покупателей, даже если бизнес небольшой.
> 
> Триггеры: новый товар, новая коллекция, необходимость распродажи, слабые продажи, отсутствие качественного контента, первый запуск бизнеса.
> 
> Барьер доверия: «AI изменит мой товар», «я не умею запускать рекламу», «куда уйдут деньги», «как получу оплату», «не будет ли скрытых платежей». Ответы должны быть основаны на реально реализованных возможностях и опубликованных условиях.
> 

<a id="src-1-008"></a>

### SRC-1-008 — 07. Product Modules — что планируется

Источник: [1.md L107–L128](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/1.md#L107-L128) · mapped to §03–24 · status: historical/reference evidence.

> ## 07. Product Modules — что планируется
> 
> ### AI Product Editor
> 
> Помощь с названием и описанием товара, подготовка карточки, цена, необязательная себестоимость, наличие. Расчёт валовой прибыли на единицу: цена минус себестоимость; маржа: валовая прибыль / цена × 100%. Эти показатели не учитывают рекламу, комиссии, доставку, налоги и другие расходы.
> 
> ### AI Creative Studio
> 
> Профессиональные предметные фото, lifestyle-кадры, рекламные баннеры, короткие UGC-видео, адаптация форматов под ленту, Stories/Reels. Ключевой принцип — сохранение идентичности товара. AI-материалы подлежат проверке продавцом перед использованием.
> 
> ### Publish & Promote
> 
> Подготовка продающей страницы, ссылки и рекламной кампании. Целевое развитие: Meta Marketing API для Instagram/Facebook, подключение рекламного аккаунта с разрешения клиента, утверждение бюджета и креатива, сбор статистики. Telegram — отдельный канал распространения; его платная реклама и автоматизация требуют отдельной интеграции.
> 
> ### Product Page & Checkout
> 
> Мобильная продающая страница с фото, описанием, ценой, наличием и оформлением заказа. Планируется локальная платёжная интеграция. Click — приоритетный кандидат для изучения, а не подтверждённый партнёр. Порядок расчётов, возвратов и комиссий необходимо согласовать с платёжным провайдером и юристами.
> 
> ### Sales Dashboard
> 
> Сводка заказов, выручки, расходов на продвижение и доступной экономики товара. В перспективе — оптимизация рекламы по подтверждённым событиям покупки, включая Meta Conversions API при наличии соответствующих разрешений и соблюдении требований к данным.
> 

<a id="src-2-001"></a>

### SRC-2-001 — Orior AI — студия контента с постоянными ИИ-персонажами

Источник: [2.md L1–L12](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/2.md#L1-L12) · mapped to §01–13 · status: historical/reference evidence.

> # Orior AI — студия контента с постоянными ИИ-персонажами
> 
> **Продуктовое описание · 21 декабря 2026 года · [oriorai.com](https://www.oriorai.com/)**
> 
> Orior AI помогает вести социальные сети от лица виртуального героя. Автор один раз сохраняет внешность персонажа, при необходимости добавляет товар, а затем меняет обстановку, позу, одежду и действие. Из удачного кадра можно сделать короткое видео, выбрать аккаунты и назначить время выхода.
> 
> Сервис ориентирован на **серийный контент в стиле UGC**. В этом контексте UGC означает эстетику пользовательской съёмки — селфи, распаковку, демонстрацию покупки, реакцию на экране телефона. Ролик с ИИ-персонажем сам по себе не подтверждает, что реальный покупатель пользовался товаром или оставил отзыв.
> 
> Главная единица работы в Orior — **сохранённый персонаж**. У него есть визуальные ориентиры, голос и привязанные социальные аккаунты. Товары хранятся отдельно. Один и тот же предмет можно показать с разными героями, а одного героя — использовать в нескольких кампаниях. Это позволяет менять по одному элементу сцены и сравнивать варианты.
> 
> > **Объём проверки.** Изучены публичные страницы Orior, интерактивный выбор тарифов, форма регистрации, галерея, инструкции, документация API и MCP, условия сервиса и карточка приложения для iPhone. Платные генерации, подключение соцсетей и отправка публикаций не выполнялись. Технические параметры ниже взяты из документации. Примеры кампаний и расчёты подготовлены для этого описания.
> 

<a id="src-2-002"></a>

### SRC-2-002 — Содержание

Источник: [2.md L13–L29](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/2.md#L13-L29) · mapped to §03–24 · status: historical/reference evidence.

> ## Содержание
> 
> 1. [Аудитория и задачи](#audience)
> 2. [Путь от идеи до публикации](#journey)
> 3. [Персонажи, товары и библиотека](#assets)
> 4. [Создание и редактирование изображений](#images)
> 5. [Видео, движение и речь](#video)
> 6. [Планирование и социальные сети](#publishing)
> 7. [Сообщество, шаблоны и UGC Kit](#community)
> 8. [Тарифы, кредиты и бюджет](#pricing)
> 9. [Приложение, чат-ассистенты и API](#integrations)
> 10. [Права, ограничения и данные](#rights)
> 11. [Как оценить пригодность для проекта](#evaluation)
> 12. [Источники и границы проверки](#evidence)
> 
> <a id="audience"></a>
> 

<a id="src-2-003"></a>

### SRC-2-003 — 1. Аудитория и задачи

Источник: [2.md L30–L45](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/2.md#L30-L45) · mapped to §03–24,43 · status: historical/reference evidence.

> ## 1. Аудитория и задачи
> 
> | Пользователь | Повторяющаяся задача | Как помогает Orior | Что остаётся за пользователем |
> | --- | --- | --- | --- |
> | Автор виртуального блога | Регулярно выпускать материалы с узнаваемым героем | Подставляет сохранённого персонажа в новые сцены, связывает его с аккаунтами | Характер героя, темы, последовательность истории и общение с аудиторией |
> | Бренд или интернет-магазин | Показать товар в разных ситуациях | Объединяет фотографии товара и героя в одном кадре, позволяет анимировать результат | Проверка упаковки, масштаба, свойств товара и рекламных обещаний |
> | Команда мобильного приложения | Пробовать разные вступления к демонстрации экрана | Предлагает готовые короткие реакции и создание собственных роликов | Запись экрана, текст, монтаж и оценка установок |
> | SMM-специалист или агентство | Вести несколько персонажей и клиентских аккаунтов | Хранит материалы, поддерживает параллельную генерацию и отложенную публикацию | Разрешения клиентов, согласование креативов и контроль адресатов |
> | Разработчик продукта | Встроить генерацию и выпуск материалов в свой сервис | Предоставляет API для расчёта цены, создания, отслеживания и публикации | Интерфейс, бюджет, обработка ошибок и правила для конечных пользователей |
> 
> **Где особенно полезна повторяемость.** Для каталога из десяти товаров можно оставить одного ведущего и одинаковый свет, меняя только предмет. Для теста рекламной идеи можно оставить предмет и фон, меняя ведущего. Сохранённые объекты сокращают объём повторных инструкций. Реальную точность сходства всё равно оценивают по готовым кадрам.
> 
> Основание для анализа — [обзор продукта](https://www.oriorai.com/about), [работа с персонажами и товарами](https://www.oriorai.com/developers/guides/characters) и [предложение для мобильных приложений](https://www.oriorai.com/ugc).
> 
> <a id="journey"></a>
> 

<a id="src-3-001"></a>

### SRC-3-001 — Snew — создание рекламных материалов для интернет-магазинов

Источник: [3.md L1–L11](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/3.md#L1-L11) · mapped to §01–13 · status: historical/reference evidence.

> # Snew — создание рекламных материалов для интернет-магазинов
> 
> **Продуктовое описание · 21 декабря 2026 года**  
> [Сайт](https://snew.ai/) · [Библиотека стилей](https://snew.ai/library?lang=en) · [Примеры кампаний](https://snew.ai/for?lang=en) · [Тарифы](https://snew.ai/pricing?lang=en)
> 
> **Snew превращает фотографию товара в серию изображений для магазина, рекламы и социальных сетей.** Продавец выбирает товар и пример съёмки. Сервис берёт на себя постановку кадра, формирует инструкции для генерации и предлагает варианты. Команда сравнивает их на рабочей доске, проверяет сходство с товаром и решает, что публиковать. Snew также заявляет создание видео и текстов.
> 
> Например, у парфюмерного бренда есть один снимок флакона на белом фоне. Для запуска аромата нужны главный кадр на сайт, вертикальная история и крупный план для ленты. В Snew можно подобрать три сцены с тем же флаконом, задать пропорции под каждую площадку и сравнить варианты до публикации. Главный вопрос при отборе — узнает ли покупатель в рекламе именно тот товар, который получит.
> 
> > **Что проверено.** В открытом интерфейсе изучены демо, библиотека, форма настройки изображения, регистрация и оба режима оплаты. Работа агента внутри аккаунта, доска, импорт каталога и публикация описаны по материалам Snew. Платные операции и генерация на собственных исходниках не проводились. Примеры кампаний и расчёты ниже иллюстрируют применение продукта.
> 

<a id="src-3-003"></a>

### SRC-3-003 — 2. Как устроена работа

Источник: [3.md L28–L50](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/3.md#L28-L50) · mapped to §03–24 · status: historical/reference evidence.

> ## 2. Как устроена работа
> 
> ### Откуда начать
> 
> - **С фотографии.** На [страницах кампаний](https://snew.ai/for?lang=en) можно выбрать тип товара и посмотреть подходящие сюжеты. Для первого опыта достаточно имеющегося снимка, в том числе сделанного на телефон.
> - **С визуального образца.** В [библиотеке](https://snew.ai/library?lang=en) можно сначала найти нужную композицию. На многих карточках рядом с результатом показан исходный товар. Выбор карточки открывает форму применения стиля к своему фото.
> - **С ассортимента.** Для регулярной работы Snew предлагает подключить магазин или загрузить каталог. Тогда у агента появляется контекст товаров и бренда, который можно использовать в разных кампаниях.
> 
> [Регистрация](https://snew.ai/signup?lang=en) доступна через Google или электронную почту. Публичная часть сайта предлагает английский и португальский языки. До регистрации можно изучить стили и открыть форму с предварительной стоимостью. Условия бесплатной генерации из этой формы не следуют.
> 
> ### От выбора товара до публикации
> 
> | Этап | Что делает пользователь | Что делает Snew |
> |---|---|---|
> | 1. Исходник | Выбирает товар из каталога или добавляет фото нужного варианта | Использует внешний вид товара как ориентир для будущей сцены |
> | 2. Замысел | Выбирает стиль или рассматривает предложение агента | Задаёт свет, окружение, крупность плана, реквизит и присутствие модели |
> | 3. Настройка | Задаёт пропорции, качество и при желании уточняет задачу текстом | Показывает предварительный расход кредитов |
> | 4. Создание | Подтверждает операцию | Формирует инструкции для ИИ и создаёт варианты |
> | 5. Отбор | Сопоставляет версии с исходником, меняет параметры, отбирает удачные кадры | По описанию сервиса, собирает исходные материалы и результаты на доске Board |
> | 6. Выпуск | Проверяет конкретный товар, текст и площадку, разрешает публикацию | Передаёт утверждённый материал в подключённый канал, если позволяют тариф и права |
> 
> В [демонстрации на главной](https://snew.ai/) этот путь сокращён до трёх экранов. Сначала показан оранжевый пуховик. Затем агент предлагает повседневную сцену, студийную постановку или выразительную журнальную съёмку. На заключительном экране показано десять вариаций куртки. По этому примеру нельзя определить число изображений в одном оплачиваемом запросе.
> 

<a id="src-3-004"></a>

### SRC-3-004 — 3. Что именно автоматизирует Snew

Источник: [3.md L51–L78](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/3.md#L51-L78) · mapped to §03–24 · status: historical/reference evidence.

> ## 3. Что именно автоматизирует Snew
> 
> ### Постановка кадра и библиотека стилей
> 
> **Пресет** — готовое описание съёмки. В нём заданы поведение света, расположение камеры, видимые материалы, участие модели и нежелательные детали. По [описанию команды](https://snew.ai/about?lang=en), эти решения заранее принимают специалисты по съёмке. Например, в кадре с украшением важны положение руки и отражение на металле, а при съёмке куртки — силуэт, поза и движение ткани.
> 
> В библиотеке есть общий просмотр, подборка избранных сервисом примеров и фильтры по типу товара. Snew заявляет сотни стилей, коллекции и возможность сочетать несколько направлений. Точный механизм смешивания стилей в открытой форме не показан.
> 
> Текстовый запрос необязателен. Пользователь может передать замысел выбором картинки, а в поле дополнительного контекста описать одну существенную правку. Например, «Оставьте справа свободное место под заголовок. Цветы не должны закрывать этикетку». Выполнение правки нужно проверить на результате.
> 
> ### Каталог и контекст бренда
> 
> Каталог связывает исходные фотографии с конкретными товарами. По [политике конфиденциальности](https://snew.ai/privacy?lang=en), интеграция может получать названия, описания, изображения, идентификаторы, варианты, цены и остатки. Состав передаваемых данных зависит от подключения.
> 
> По заявлению Snew, агент учитывает ассортимент, палитру и тон бренда, а также предыдущие решения пользователя. Это должно помочь сохранить общий стиль в разных сюжетах. Для магазина с несколькими цветовыми вариантами одной модели особенно важна проверка артикула и цвета на каждом изображении.
> 
> ### Creative Agent и рекомендации
> 
> Агенту отводятся две задачи. Первая — подготовить выбранную сцену без ручного составления подробных инструкций. Вторая — предложить, **какому товару сейчас нужны новые материалы**.
> 
> На странице [About](https://snew.ai/about?lang=en) Snew приводит пример с ростом трафика в выходные. Агент видит, что для товара лучше работают фотографии в повседневной обстановке, замечает нехватку свежих кадров и заранее готовит черновик. Это описанный разработчиком сценарий. Источники статистики, способ расчёта конверсии и условия автоматического запуска публично не раскрыты.
> 
> ### Board, кампании и контроль человека
> 
> **Board** — рабочая доска с исходниками, предложениями агента и вариантами результата. Здесь команда может сопоставить направления и изменить товар, модель в кадре, формат или стиль. Кампания объединяет материалы одной маркетинговой задачи, например запуска новой коллекции. Публичное описание не уточняет, как устроены совместное редактирование, роли и история версий.
> 
> Решение о выпуске остаётся за владельцем магазина или уполномоченной командой. По [условиям Snew](https://snew.ai/terms?lang=en), доступ к каталогу сам по себе не даёт разрешения на все будущие публикации. Для изменения карточки требуется разрешённое действие или настроенная пользователем автоматизация.
> 

<a id="src-3-006"></a>

### SRC-3-006 — 5. Товарные категории и проверка точности

Источник: [3.md L103–L125](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/3.md#L103-L125) · mapped to §03–24,43 · status: historical/reference evidence.

> ## 5. Товарные категории и проверка точности
> 
> На сайте есть два связанных справочника. [Обзор категорий](https://snew.ai/categories?lang=en) описывает 14 направлений. [Раздел кампаний](https://snew.ai/for?lang=en) подробнее разбирает девять задач, в том числе отдельно показывает обувь, еду и напитки. В библиотеке при проверке было восемь товарных фильтров. Например, в ней еда и напитки объединены, а в разделе кампаний у каждой из этих групп своя страница.
> 
> Примеры в таблице опираются на страницы Snew. Последний столбец объединяет предупреждения сервиса и практические рекомендации для отбора.
> 
> | Категория | Пример постановки | Что сверить с реальным товаром |
> |---|---|---|
> | [Одежда](https://snew.ai/for/fashion?lang=en) | Студийный силуэт, уличный образ или ткань в движении | Крой, длину, принт, швы и фактуру. Изображение не доказывает точность посадки |
> | [Косметика](https://snew.ai/for/beauty?lang=en) | Тюбик у лица, пена или капля средства на просвет | Оттенок, консистенцию и маркировку. Изображение кожи не подтверждает эффект средства |
> | [Парфюмерия](https://snew.ai/for/fragrance?lang=en) | Флакон среди цветов, во льду или в направленном свете | Геометрию стекла, крышку, логотип, цвет жидкости и надписи |
> | [Еда](https://snew.ai/for/food?lang=en) и [напитки](https://snew.ai/for/beverages?lang=en) | Завтрак с упаковкой, банка в руке, бутылка со льдом | Состав, порцию, объём и способ открытия. По одной коробке трудно восстановить вид содержимого |
> | [Спорт и фитнес](https://snew.ai/categories/sport?lang=en) | Беговая экипировка в движении, [обувь](https://snew.ai/for/footwear?lang=en) в низком ракурсе | Подошву, шнуровку, рисунок ткани и положение предмета при использовании |
> | [Пищевые добавки](https://snew.ai/for/supplements?lang=en) | Банка рядом с шейкером и мерной ложкой | Состав, дозировку, маркировку и отсутствие вымышленных обещаний пользы |
> | [Очки](https://snew.ai/for/eyewear?lang=en) | Фронтальный портрет или крупный план линзы | Переносицу, толщину оправы, дужки и оттенок линз. Для подбора размера нужна отдельная проверка |
> | [Дом и декор](https://snew.ai/categories/home?lang=en) | Лампа, кресло или ковёр в жилом интерьере | Масштаб относительно мебели, пропорции, отделку и цвет |
> | [Фармацевтика и уход](https://snew.ai/categories/wellness?lang=en) | Дозатор или тюбик на светлой поверхности | Инструкции и обязательные надписи, достоверность заявлений о свойствах |
> | [Украшения](https://snew.ai/for/jewelry?lang=en) | Кольцо на руке, макро оправы или предметный натюрморт | Число камней, крепления, гравировку, застёжку и оттенок металла |
> | [Зоотовары](https://snew.ai/categories/pets?lang=en) | Животное рядом с миской или на лежанке | Размер относительно животного, комплектацию и реалистичность использования |
> | [Электроника](https://snew.ai/categories/electronics?lang=en) | Наушники или часы с контурным освещением | Разъёмы, органы управления, экран, маркировку и модель устройства |
> | [Детские товары](https://snew.ai/categories/kids?lang=en) | Игрушка или текстиль в детской комнате | Масштаб, возрастную уместность сцены и разрешения на использование исходных фото людей |
> | [Аксессуары](https://snew.ai/categories/accessories?lang=en) | Сумка в руке или крупный план кожи | Строчку, фурнитуру, ремешок, фактуру и реальный размер |
> 

<a id="src-3-007"></a>

### SRC-3-007 — 6. Три примера использования

Источник: [3.md L126–L141](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/3.md#L126-L141) · mapped to §03–24 · status: historical/reference evidence.

> ## 6. Три примера использования
> 
> ### Запуск аромата
> 
> У бренда есть фотография флакона. Для страницы коллекции можно выбрать свет, проходящий через стекло, для ленты — композицию с цветами, для истории — портрет с флаконом. На [странице парфюмерии](https://snew.ai/for/fragrance?lang=en) эти идеи представлены как *Light through glass*, *Botanical pedestal* и *Face & bottle*.
> 
> Команда сравнивает сцены на доске. Если на самом выразительном кадре изменилась форма крышки, его возвращают на доработку. В итоговую серию входят только варианты, в которых покупатель видит один и тот же флакон и может прочитать название.
> 
> ### Новая коллекция одежды
> 
> Магазин готовит серию из нескольких изделий. Сначала на одном жакете команда сравнивает нейтральный студийный портрет и уличный кадр. Затем применяет удачное направление к остальным вещам и проверяет, совпадают ли свет, крупность плана и цветовая гамма серии. Для карточки сохраняет реальные фотографии кроя и деталей. Стилизованные кадры идут в подборку коллекции и рекламу.
> 
> ### Обновление рекламы напитка
> 
> У производителя есть фотография банки и два варианта подачи. На одном изображении покупатель видит упаковку крупно, на втором — как человек берёт охлаждённую банку. Маркетолог выбирает одинаковый формат для обоих вариантов, сверяет вкус, объём и этикетку. Затем команда может сравнить реакцию аудитории на рекламной площадке. Встроенный в Snew инструмент A/B-тестирования в открытых материалах не описан.
> 

<a id="src-4-001"></a>

### SRC-4-001 — Snew — Автономная креативная команда для e-commerce

Источник: [4.md L1–L9](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/4.md#L1-L9) · mapped to §01–13 · status: historical/reference evidence.

> # Snew — Автономная креативная команда для e-commerce
> 
> **Snew** — это агентная (agentic) креативная агентство для интернет-магазинов и e-commerce брендов. Сервис превращает обычные фотографии товаров в on-brand кампанийные изображения, видео и контент в масштабе с помощью автономных агентов. Не нужна фотостудия, сложные промпты и долгие продакшен-циклы.
> 
> > Мы превращаем фото товара в кампанию.  
> > Snew — агентное креативное агентство для e-commerce: агенты, которые изучают ваш бренд, направляют съёмку и возвращают кампанийные изображения, готовые к публикации.
> 
> Snew позиционирует себя как **первая автономная AI-креативная агентство, созданная для масштабирования маркетинга e-commerce брендов**.
> 

<a id="src-4-007"></a>

### SRC-4-007 — Целевая аудитория

Источник: [4.md L68–L75](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/4.md#L68-L75) · mapped to §03–24,43 · status: historical/reference evidence.

> ## Целевая аудитория
> 
> - E-commerce команды, которые публикуют больше креатива, чем успевают снимать.
> - Бренды без собственной студии.
> - Дизайнеры и фотографы, которым нужно, чтобы первые 90% были готовы, чтобы они могли сфокусироваться на финальных 10%.
> - Продавцы, которые сами являются всем маркетинговым отделом.
> - Команды, которым нужны частые, консистентные и on-brand визуалы для запусков, сезонных акций и форматов под разные каналы.
> 

<a id="src-4-010"></a>

### SRC-4-010 — Компания и контекст

Источник: [4.md L91–L98](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/4.md#L91-L98) · mapped to §03–24 · status: historical/reference evidence.

> ## Компания и контекст
> 
> Основан в 2025 году. На момент конца 2026 года — без привлечённого финансирования. Создан командой под руководством JP (@joaopaulots), ранее работавшего в Webflow и HUGE, с опытом агентства superskills.design.
> 
> Продукт разрабатывался с сильным фокусом на автономные/агентные процессы. Ранние версии поддерживали подключение каталога Shopify для рекомендаций креатива и быстрой публикации. Лендинг и продукт активно развиваются публично.
> 
> **Контакт:** contact@snew.ai (вопросы, партнёрства, пресса). Для оценки сервиса командой команда предпочитает показать библиотеку стилей на звонке.
> 

<a id="src-4-011"></a>

### SRC-4-011 — Дифференциаторы

Источник: [4.md L99–L107](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/4.md#L99-L107) · mapped to §03–24 · status: historical/reference evidence.

> ## Дифференциаторы
> 
> - **Направленно, а не шаблонно** — стили это письменные креативные брифы с конкретными решениями, а не многоразовые фильтры.
> - **Агенты, которые действуют** — проактивные рекомендации и начатая работа на основе каталога, палитры, календаря и сигналов, а не только генерация по запросу.
> - **Без студии и без промптов** — используются существующие фото товаров, направление и продакшен берёт на себя система.
> - **On-brand в масштабе** — изучение бренда применяется последовательно ко всей библиотеке.
> - **Сохраняется человеческий контроль** — ревью и правки на досках перед публикацией.
> - **Нативно для e-commerce** — построен вокруг каталогов, магазинов, публикации в каналы и реальных потребностей онлайн-продавцов.
> 

<a id="src-5-001"></a>

### SRC-5-001 — Orior AI — Продуктовое описание сервиса

Источник: [5.md L1–L8](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/5.md#L1-L8) · mapped to §01–13 · status: historical/reference evidence.

> # Orior AI — Продуктовое описание сервиса
> 
> **Официальный сайт:** [https://www.oriorai.com/](https://www.oriorai.com/)  
> **Контактная поддержка:** `support@oriorai.com`  
> **Категория:** Generative AI / UGC Content Automation / AI Influencers Platform  
> 
> ---
> 

<a id="src-5-003"></a>

### SRC-5-003 — 2. Целевая аудитория

Источник: [5.md L17–L27](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/5.md#L17-L27) · mapped to §03–24,43 · status: historical/reference evidence.

> ## 2. Целевая аудитория
> 
> Платформа охватывает как сегмент B2C (соло-авторы), так и B2B (маркетинговые команды и агентства):
> 
> * **Соло-креаторы и виртуальные инфлюенсеры** — создание и ведение AI-блогеров без необходимости проводить реальные фотосессии.
> * **Основатели приложений и SaaS-продуктов** — быстрое производство UGC-креативов для продвижения продуктов в соцсетях и платной рекламе.
> * **Growth-маркетологи и перформанс-команды** — масштабирование тестирования креативов, воспроизведение вирусных форматов и поз с привязкой к бренду.
> * **Маркетинговые и креативные агентства** — управление десятками персонажей и продуктов клиентов в едином рабочем пространстве.
> 
> ---
> 

<a id="src-6-001"></a>

### SRC-6-001 — Snew.ai — Продуктовое описание сервиса

Источник: [6.md L1–L2](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/6.md#L1-L2) · mapped to §01–13 · status: historical/reference evidence.

> # Snew.ai — Продуктовое описание сервиса
> 

<a id="src-6-006"></a>

### SRC-6-006 — 5. Специализация по вертикалям e-commerce

Источник: [6.md L52–L74](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/6.md#L52-L74) · mapped to §03–24 · status: historical/reference evidence.

> ## 5. Специализация по вертикалям e-commerce
> 
> Одной из ключевых продуктовых особенностей Snew является глубокая проработка режиссуры под **14 конкретных категорий e-commerce**:
> 
> | Категория | Особенности визуальной режиссуры в Snew |
> | :--- | :--- |
> | **Fashion (Одежда)** | Одежда на моделях с редакционным (editorial) светом — создание кампаний еще до съемки реального лукбука. |
> | **Beauty (Косметика)** | Фокус на коже, текстурах и свете; упаковка в момент использования на реальных лицах и руках. |
> | **Fragrance (Парфюмерия)** | Направленный свет, выверенный акцентный блик и визуальный мир, выстроенный вокруг флакона. |
> | **Food & Drink (Еда и напитки)** | Аппетитная подача: продукт в руке, на столе, в момент открытия упаковки. |
> | **Sport & Fitness (Спорт и фитнес)** | Динамика и движение (пот, хват, скорость), при этом товар остается самым четким объектом в кадре. |
> | **Supplements (БАДы и спортпит)** | Подача через ежедневный ритуал: банка, мерная ложка, шейкер в естественном дневном свете. |
> | **Eyewear (Очки)** | Очки на реальном лице, реалистичная прозрачность линз, акцентное крупное кадрирование оправы. |
> | **Home & Decor (Дом и декор)** | «Живые» интерьеры, точное соблюдение масштаба предмета в контексте комнаты. |
> | **Pharma & Wellness (Фарма и велнес)** | Спокойная, клиническая эстетика: чистые поверхности, честный свет, без лишней театральности. |
> | **Jewelry (Ювелирные изделия)** | Макросъемка, просчитанный блик, теплое боке и правдоподобная передача фактуры металла. |
> | **Pets (Товары для животных)** | Товар в кадре вместе с животным в процессе использования (миска, лежанка и т. д.). |
> | **Electronics (Электроника)** | Инженерный свет, контролируемый контровой свет (rim light), зеркальный блик и градиент из палитры бренда. |
> | **Kids (Детские товары)** | Мягкий свет, камерный масштаб, теплая атмосфера без искусственных «стоковых» улыбок. |
> | **Accessories (Аксессуары)** | Сумки, кожа и мелкие товары в руках и при ношении со светом, подчеркивающим качество материала. |
> 
> ---
> 

<a id="src-6-007"></a>

### SRC-6-007 — 6. Целевая аудитория

Источник: [6.md L75–L82](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/6.md#L75-L82) · mapped to §03–24,43 · status: historical/reference evidence.

> ## 6. Целевая аудитория
> 
> * **Владельцы D2C-брендов и интернет-магазинов**, которым нужно быстро и регулярно обновлять визуал для каталога, соцсетей и таргетированной рекламы.
> * **E-commerce маркетологи и контент-менеджеры**, отвечающие за запуск сезонных кампаний и тестирование креативов без раздувания бюджета на продакшн.
> * **Бренды с широким ассортиментом (большим количеством SKU)**, для которых классическая студийная съемка каждого товара экономически нецелесообразна.
> 
> ---
> 

<a id="src-7-001"></a>

### SRC-7-001 — Orior AI — Детальное продуктовое описание

Источник: [7.md L1–L8](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/7.md#L1-L8) · mapped to §01–13 · status: historical/reference evidence.

> # Orior AI — Детальное продуктовое описание
> 
> **Сайт:** [https://www.oriorai.com/](https://www.oriorai.com/)  
> **Слоган:** The new era of influencing. Create a consistent AI character and grow your brand with photos and videos at scale across every platform.  
> **Категория:** AI-платформа для создания фотореалистичных UGC-персонажей (User-Generated Content), генерации изображений и видео с идеальной консистентностью лица, а также автоматической публикации в социальные сети.
> 
> ---
> 

<a id="src-7-002"></a>

### SRC-7-002 — 1. Что это за сервис

Источник: [7.md L9–L18](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/7.md#L9-L18) · mapped to §03–24 · status: historical/reference evidence.

> ## 1. Что это за сервис
> 
> Orior AI — это платформа, которая позволяет создавать **одного постоянного фотореалистичного AI-персонажа** (виртуального инфлюенсера / бренд-амбассадора) и генерировать с ним бесконечное количество фото и видео в любых позах, сценах и стилях. Затем контент можно публиковать в один клик на 6 платформ: Instagram, TikTok, YouTube, X (Twitter), Threads и Snapchat.
> 
> Главное отличие от большинства AI-генераторов — **идеальная консистентность лица** (face, hair, eyes, style, jewelry matching). Персонаж выглядит одинаково во всех генерациях, без «дрифта» и пластикового AI-look.
> 
> Сервис позиционируется как «новая эра инфлюенсинга» и полный пайплайн для UGC: от создания персонажа до готового поста в соцсетях.
> 
> ---
> 

<a id="src-7-003"></a>

### SRC-7-003 — 2. Миссия

Источник: [7.md L19–L24](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/7.md#L19-L24) · mapped to §03–24,43 · status: historical/reference evidence.

> ## 2. Миссия
> 
> > Orior AI строит самую мощную платформу для создания фотореалистичных AI-персонажей. Мы верим, что каждый — от соло-креаторов до глобальных агентств — должен иметь возможность производить потрясающий консистентный контент без затрат, времени и сложности традиционного продакшена.
> 
> ---
> 

<a id="src-7-008"></a>

### SRC-7-008 — 7. Целевая аудитория

Источник: [7.md L123–L135](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/7.md#L123-L135) · mapped to §03–24,43 · status: historical/reference evidence.

> ## 7. Целевая аудитория
> 
> - Соло-креаторы и фаундеры приложений/SaaS
> - Growth-маркетологи
> - Агентства, которые ведут несколько брендов
> - Владельцы persona / faceless-аккаунтов
> - Бренды e-commerce, которым нужен постоянный UGC-контент
> - Команды, которым нужно масштабировать short-form видео и фото без съёмок
> 
> По данным TrustMRR: ~12 000 пользователей, B2B + B2C.
> 
> ---
> 

<a id="src-7-010"></a>

### SRC-7-010 — 9. Дополнительная информация о компании

Источник: [7.md L155–L166](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/7.md#L155-L166) · mapped to §03–24 · status: historical/reference evidence.

> ## 9. Дополнительная информация о компании
> 
> - **Основан:** декабрь 2025
> - **Локация:** Германия
> - **Команда:** 2–5 человек
> - **Статус:** Bootstrapped
> - **Выручка** (по TrustMRR, верифицировано через Stripe): All-time ~$20K+, MRR ~$800
> - **Контакт:** support@oriorai.com
> - Политики: GDPR-compliant, Privacy Policy и Terms of Use на сайте.
> 
> ---
> 

## Creative workflows & product modules

<a id="src-1-002"></a>

### SRC-1-002 — 01. Product DNA — что такое TEZSOT

Источник: [1.md L13–L26](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/1.md#L13-L26) · mapped to §25–53,54–60,125 · status: historical/reference evidence.

> ## 01. Product DNA — что такое TEZSOT
> 
> **TEZSOT — AI-платформа для быстрого запуска онлайн-продаж товаров.** Она объединяет подготовку контента, создание продающей страницы, продвижение и приём оплаты в одном простом пользовательском сценарии.
> 
> Название передаёт идею «продай быстро» (ассоциация с узбекским *tez sot*). Продукт создаётся в первую очередь для предпринимателей Узбекистана, которые продают через Instagram, Telegram и другие цифровые каналы, но не хотят самостоятельно осваивать сложные инструменты электронной коммерции и рекламы.
> 
> **Концепция в одном предложении:** добавьте фотографию товара или ссылку, подготовьте товар к продаже, создайте рекламные материалы, опубликуйте страницу и начните принимать заказы и оплату.
> 
> **Ключевая идея:** TEZSOT сокращает путь от товара до покупателя. Это не просто генератор картинок, конструктор сайтов, рекламный кабинет или платёжная ссылка — это единый сценарий продажи.
> 
> **Миссия:** сделать цифровые продажи доступными любому предпринимателю, независимо от его знаний маркетинга и технологий.
> 
> **Видение:** стать простым инструментом запуска и управления онлайн-продажами для малого бизнеса Узбекистана, с дальнейшим выходом на рынки Центральной Азии.
> 

<a id="src-1-007"></a>

### SRC-1-007 — 06. Product Journey — от первого знакомства до продажи

Источник: [1.md L91–L106](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/1.md#L91-L106) · mapped to §25–53,54–60,125 · status: historical/reference evidence.

> ## 06. Product Journey — от первого знакомства до продажи
> 
> | Этап | Экран / модуль | Польза для продавца |
> |---|---|---|
> | 00 | Intro | Понять идею TEZSOT с первого взгляда |
> | 01 | Add Product | Добавить фото из камеры/галереи или ссылку; проверить и сохранить черновик |
> | 02 | Product Editor | Проверить название, описание, цену, себестоимость, наличие и валовую прибыль |
> | 03 | AI Creative Studio | Подготовить предметные фото, lifestyle, рекламные баннеры и UGC-видео |
> | 04 | Publish & Promote | Подготовить публикацию, выбрать каналы, утвердить креативы и рекламный бюджет |
> | 05 | Product Page & Checkout | Дать покупателю страницу товара и способ оформить и оплатить заказ |
> | 06 | Sales Dashboard | Показать продажи, расходы, экономику и результаты продвижения |
> 
> **Целевой путь:** фото → товар → контент → публикация/реклама → заказ/оплата → аналитика.
> 
> AI должен помогать продавцу, а не скрывать принятие решений: пользователь проверяет карточку товара, утверждает материалы и рекламный бюджет. Генерация не должна менять значимые характеристики товара или придумывать неподтверждённые свойства.
> 

<a id="src-2-005"></a>

### SRC-2-005 — 3. Персонажи, товары и библиотека

Источник: [2.md L73–L106](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/2.md#L73-L106) · mapped to §34–50,68–80,125 · status: historical/reference evidence.

> ## 3. Персонажи, товары и библиотека
> 
> ### Из чего состоит проект
> 
> | Объект | Что хранит или задаёт | Как применяется |
> | --- | --- | --- |
> | Персонаж | Имя, внешность, исходные портреты или выбранный образ, голос | Повторно используется в изображениях и роликах. К нему привязываются социальные аккаунты |
> | Товар | Название, категория и фотографии предмета | Сочетается с разными персонажами, позами и сценами |
> | Референс сцены | Поза, положение камеры, фон, кадрирование и свет | Задаёт постановку конкретной фотографии |
> | Дополнительный референс | Отдельные детали, например куртка или интерьер | На него можно сослаться в тексте по метке |
> | Генерация | Запрос, статус, стоимость, результат или ошибка | Появляется в библиотеке, может стать основой следующего материала |
> | Публикация | Персонаж, готовые материалы, площадки, подпись, время и результат отправки | Связывает один комплект материалов с одной или несколькими соцсетями |
> 
> ### Как задать внешность
> 
> - **По фото.** Для сохранённого персонажа API принимает от одного до трёх портретов одного человека. Предпочтителен чёткий снимок анфас при ровном освещении. Дополнительные ракурсы помогают воспроизвести профиль. Для чужой внешности нужно согласие.
> - **По готовому образу.** Каталог содержит готовые портреты и настраиваемые варианты. В последних можно выбирать тон кожи, цвет волос и глаз, телосложение и возрастную группу.
> - **По описанию.** Веб-руководство предлагает описать внешность и стиль словами. Для интеграций отдельно документированы создание по фото и выбор из каталога. Запрос на произвольный портрет и сохранение постоянного персонажа — разные операции.
> - **Для одного кадра.** Параметр `character_image` позволяет передать фотографию лица без создания профиля. Для серии используют `character_id`. Отказ от сохранения профиля сам по себе не означает немедленного удаления загруженного файла.
> 
> ### Как использовать товар повторно
> 
> Для карточки принимаются от одной до трёх фотографий. Лучше показать предмет на простом фоне, дать читаемый ракурс этикетки и второй вид, раскрывающий объём. Сохранённый товар можно соединить с персонажем в фотографии или видео. В тексте задают действие, например «держит коробку за нижний край» или «ставит флакон рядом с зеркалом».
> 
> При проверке кадра важны **буквы, пропорции, цвет, число деталей и реальный способ использования**. Особенно тщательно стоит проверять мелкий текст, отражения и объекты за пальцами. Обещание сервиса сохранить форму упаковки не заменяет сверку с оригиналом.
> 
> ### Что остаётся в библиотеке
> 
> Готовые изображения и видео доступны в Orior Library, в том числе после работы через интеграции. Их можно открыть, скачать или использовать для публикации. Удаление товара сохраняет уже созданные материалы. Удаление персонажа убирает его фотографии и отключает связанные социальные аккаунты, но прежние генерации остаются. Для полного удаления материалов потребуется отдельно проверить библиотеку и уже опубликованные копии.
> 
> Подробности — [создание первого персонажа](https://www.oriorai.com/blog/free-ai-character-generator), [справочник персонажей](https://www.oriorai.com/developers/reference/characters), [справочник товаров](https://www.oriorai.com/developers/reference/products) и [статусы генераций](https://www.oriorai.com/developers/generations).
> 
> <a id="images"></a>
> 

<a id="src-2-006"></a>

### SRC-2-006 — 4. Создание и редактирование изображений

Источник: [2.md L107–L131](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/2.md#L107-L131) · mapped to §34–50,68–80,125 · status: historical/reference evidence.

> ## 4. Создание и редактирование изображений
> 
> **Сцена по тексту.** Пользователь выбирает героя и описывает действие, окружение, свет и камеру. В API за обработку отвечает единый режим `orior-image`. По документации, Orior анализирует входные материалы, объединяет их с инструкцией и отправляет итоговый запрос модели генерации. При сбое возможен переход к другому провайдеру.
> 
> **Перенос позы — Copy a pose.** В разделе Create image пользователь загружает фотографию сцены и выбирает своего героя либо разовое фото лица. Пустое описание означает, что нужно максимально сохранить постановку. Для локального изменения достаточно указать отличие, например «оставь ракурс и свет, замени куртку на синюю». Руководство для этой формы указывает JPG или PNG меньше 10 МБ.
> 
> **Несколько ориентиров.** В одном запросе можно разделить задачу между источниками. Профиль отвечает за лицо, снимок сцены — за постановку, карточка товара — за предмет, а дополнительные изображения — за детали. Например, фраза «рубашка как на `@ref1`, сумка как на `@ref2`» задаёт роль каждого снимка.
> 
> **Редактирование исходника.** В API режим `edit` изменяет переданное изображение сцены напрямую. Если задан идентификатор сохранённого персонажа, этот флаг игнорируется. Для изменения фона исходной фотографии и переноса в неё нового героя нужны разные настройки.
> 
> | Параметр API изображений | Возможности |
> | --- | --- |
> | Текст | До 5 000 символов |
> | Качество | 1K по умолчанию, также 2K и 4K |
> | Вертикальные форматы | 9:16 по умолчанию, 2:3, 3:4, 4:5 |
> | Квадрат и горизонтальные форматы | 1:1, 3:2, 4:3, 5:4, 16:9, 21:9 |
> | Дополнительные изображения | До шести с именованными метками |
> | Что меняет цену | Разрешение. Выбор пропорций, персонажа, товара и референсов не увеличивает цену отдельного изображения |
> 
> Для вертикального видео удобно сразу задать 9:16. Если материал нужен и в ленте 4:5, товар и лицо лучше держать ближе к центру либо подготовить отдельный вариант. Варианты 1K и 2K стоят одинаково по опубликованной таблице.
> 
> См. [руководство Copy a pose](https://www.oriorai.com/blog/copy-any-pose-onto-your-ai-character), [Images API](https://www.oriorai.com/developers/reference/images) и [требования к загрузкам](https://www.oriorai.com/developers/media). Лимит API для изображения составляет 20 МБ, у формы Copy a pose он ниже.
> 
> <a id="video"></a>
> 

<a id="src-2-007"></a>

### SRC-2-007 — 5. Видео, движение и речь

Источник: [2.md L132–L171](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/2.md#L132-L171) · mapped to §34–50,68–80,125 · status: historical/reference evidence.

> ## 5. Видео, движение и речь
> 
> Orior поддерживает три основных способа начать ролик.
> 
> 1. **Из утверждённого кадра.** Пользователь передаёт изображение и описывает движение объекта и камеры. Когда готовый стартовый кадр используется без дополнительной композиции, API не берёт отдельную плату за его создание.
> 2. **Из описания, персонажа или пары «персонаж и товар».** Orior сначала создаёт начальный кадр, затем анимирует его. Это удобно для быстрого черновика, но проверка первого кадра до анимации даёт больше контроля над видом товара.
> 3. **Из образца движения.** В Kling 3.0 Motion Control пользователь передаёт клип с движением и изображение или персонажа. Этот режим подходит для жестов, танца и движений тела. Система рассчитывает стоимость по фактической продолжительности образца.
> 
> ### Модели и параметры
> 
> В [каталоге API](https://www.oriorai.com/developers/models) описано 11 вариантов, включая быстрые версии и специальный режим переноса движений. Стоимость в последнем столбце указана **в кредитах API за один ролик** до возможной доплаты за стартовый кадр.
> 
> | Модель | Длительность, с | Разрешение | Генерация звука | Пример цены |
> | --- | --- | --- | --- | --- |
> | Seedance 2.5 | 4, 8, 12 | 480p, 720p, 1080p | Да | 8 с, 1080p — 44 |
> | Seedance 2.0 | 4, 8, 12 | 480p, 720p | Да | 8 с, 720p — 30 |
> | Seedance 2.0 Mini | 4, 8, 12 | 480p, 720p | Да | 8 с, 720p — 16 |
> | Kling 3.0 | 3–15 | 720p, 1080p | Опционально | 10 с, 1080p — 32 без звука или 48 со звуком |
> | Kling 3.0 Motion Control | 1–30 по образцу | 720p, 1080p | Нет | 10 с, 1080p — 30 |
> | Wan 2.6 | 5, 10, 15 | 720p, 1080p | Нет | 10 с, 1080p — 26 |
> | MiniMax H3 | 4–15 | 768p, 2K | Нет | 6 с, 2K — 20 |
> | Gemini Omni Flash | 4, 6, 8, 10 | 720p, 1080p, 4K | Да | 8 с, 1080p — 30, в 4K — 58 |
> | Grok Imagine 1.5 | 4, 6, 8, 10, 12, 15 | 480p, 720p | Да | 10 с, 720p — 36 |
> | Veo 3 | 8 | 1080p | Да | 8 с — 30 |
> | Veo 3 Fast | 8 | 1080p | Да | 8 с — 8 |
> 
> **Как выбирать.** Для первого восьмисекундного теста со звуком можно оценить Veo 3 Fast. Если важна точная длительность в пределах 3–15 секунд, подойдёт Kling 3.0. Если решающую роль играет заданный жест, нужен Motion Control. Для восьмисекундной сцены в 4K в приведённом каталоге есть Gemini Omni Flash. Это подбор по параметрам и цене. Сравнительные тесты реалистичности моделей не проводились.
> 
> ### Речь и дополнительные материалы
> 
> Для персонажа можно выбрать голос из каталога с указанием языка, акцента и образцом звучания. Для совместимых моделей предусмотрена передача аудио через `narration_audio`. Orior также заявляет синхронизацию губ. Наличие звука у модели ещё не подтверждает точность произношения, поддержку конкретного голоса или возможность использовать произвольную запись.
> 
> Для ролика на узбекском языке стоит сначала проверить короткую реплику с названием бренда и местным топонимом. Доступность нужного узбекского голоса в публичной документации подтвердить не удалось.
> 
> Видео принимает до восьми дополнительных изображений. Сколько из них увидит сама видеомодель, зависит от выбранного варианта. Например, для Kling 3.0 предел составляет три, для Veo 3 — два. У ряда моделей референсы влияют только на первый кадр. Поэтому предмет, который должен сохраняться в движении, полезно проверить в начале, середине и конце клипа.
> 
> Для истории длиной в минуту разумно заложить несколько сцен и отдельный монтаж. Указанные длительности относятся к одной генерации. Подробности доступны в [Videos API](https://www.oriorai.com/developers/reference/videos) и [каталоге голосов](https://www.oriorai.com/developers/reference/voices).
> 
> <a id="publishing"></a>
> 

<a id="src-2-009"></a>

### SRC-2-009 — 7. Сообщество, шаблоны и UGC Kit

Источник: [2.md L202–L217](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/2.md#L202-L217) · mapped to §34–50,68–80,125 · status: historical/reference evidence.

> ## 7. Сообщество, шаблоны и UGC Kit
> 
> ### Галерея и шаблоны
> 
> На странице [Community](https://www.oriorai.com/gallery) можно без входа просматривать опубликованные работы и имена авторов. В карточке iPhone-приложения описаны шаблоны для повторения визуального стиля и рейтинг авторов. [Правила сообщества](https://www.oriorai.com/community-guidelines) предусматривают жалобы на публикации и аккаунты, блокировку пользователей и модерацию. Публикация в галерее — отдельное действие. Наличие материала в личной библиотеке не подтверждает, что автор открыл его для других.
> 
> ### Готовые реакции для рекламы приложений
> 
> [UGC Kit](https://www.oriorai.com/ugc) — комплект из **300 готовых вертикальных роликов** с пятью виртуальными авторами и семью типами реакций. Длина каждого фрагмента составляет 2–5 секунд, разрешение — 1080p. По описанию Orior, в клипах нет текста, звука и водяных знаков. Фрагменты можно скачать по одному или архивом по выбранному автору.
> 
> Типовой приём — начать ролик с удивлённой реакции, добавить короткую фразу, затем показать реальную запись экрана приложения. Изменение текста поверх одного и того же фрагмента позволяет протестировать разные вступления без новой генерации.
> 
> **Как устроен доступ.** Страница акции связывает начальное предложение с подпиской Influencer за €39 в месяц для первых 50 покупателей и описывает дальнейший переход на Agency за €99 в месяц. При проверке страницы тарифов комплект отображался у обоих планов. Доступность предложения следует сверять при оформлении. По условиям акции полученные клипы остаются в аккаунте после отмены подписки. Кредиты и возможность постинга зависят от действующего плана. Цена €39 относится к возобновляемой подписке.
> 
> <a id="pricing"></a>
> 

<a id="src-3-002"></a>

### SRC-3-002 — 1. Задача продукта и аудитория

Источник: [3.md L12–L27](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/3.md#L12-L27) · mapped to §25–53,54–60,125 · status: historical/reference evidence.

> ## 1. Задача продукта и аудитория
> 
> Магазину регулярно нужны новые изображения одних и тех же товаров. При запуске коллекции важно показать ассортимент в одном стиле, перед праздниками — сменить обстановку, а при выходе на новую площадку — заново скомпоновать кадр. Для каждой такой задачи приходится искать референсы, планировать съёмку и отбирать материал.
> 
> Snew переносит часть этих решений в библиотеку готовых постановок. Один и тот же замысел можно применить к нескольким товарам, а для одного товара можно быстро сравнить разные замыслы. Особенно полезен такой подход, когда у команды уже есть хорошие исходные фотографии, но мало времени на подготовку новых сюжетов.
> 
> | Кто пользуется | Повседневная задача | Какую часть работы можно поручить Snew |
> |---|---|---|
> | Владелец небольшого магазина | Самостоятельно подготовить запуск новинки | Подобрать постановку по визуальному образцу и получить первые варианты из фото на телефон |
> | Менеджер каталога | Обновить изображения линейки товаров | Использовать данные магазина и повторять выбранный стиль для разных позиций |
> | Маркетолог или специалист по соцсетям | Подготовить несколько версий рекламы к одной дате | Сравнить предметный кадр и сюжет с человеком, адаптировать композиции под нужные площадки |
> | Фотограф, дизайнер, арт-директор | Выбрать свет, ракурс и окружение до финальной обработки | Собрать и сопоставить черновые варианты, затем доработать выбранные |
> | Команда нескольких брендов | Развести визуальные стили и ассортимент марок | Использовать контекст каждого бренда в пределах тарифа и проверять принадлежность материалов перед публикацией |
> 
> Источник позиционирования и описания аудитории — [страница о продукте](https://snew.ai/about?lang=en). Распределение задач по ролям выше служит примером организации работы. Оно не описывает систему прав доступа в приложении.
> 

<a id="src-3-005"></a>

### SRC-3-005 — 4. Материалы и форматы

Источник: [3.md L79–L102](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/3.md#L79-L102) · mapped to §34–50,68–80,125 · status: historical/reference evidence.

> ## 4. Материалы и форматы
> 
> | Результат | Для чего подходит | Что удалось установить |
> |---|---|---|
> | Изображения | Карточки, баннеры, лента, истории, сезонные кампании | Подробно показаны предметные сцены, кадры с людьми, макро, интерьеры, стилизация движения и параметры генерации |
> | Видео | Ролики о товаре и материалы кампаний | Создание видео указано в тарифах и условиях. Длительность, звук, монтаж, доступные модели и форматы экспорта требуют проверки в аккаунте |
> | Тексты | Сопровождение кампаний | Условия упоминают создание и редактирование текста. Конкретные шаблоны, языки и автоматическое обновление описаний товаров не подтверждены |
> 
> ### Настройки изображения до регистрации
> 
> В [подборке для парфюмерии](https://snew.ai/library?lang=en&seg=fra) при выборе **Fragrance — Integrated Flower** открывается форма загрузки. Она принимает **JPEG, PNG или WebP размером до 10 МБ**. Без фотографии кнопка генерации неактивна. Можно добавить пояснение, задать пропорции и выбрать качество HD, 2K или 4K.
> 
> В меню присутствуют исходные пропорции и 13 заданных соотношений сторон.
> 
> | Задача по подсказкам интерфейса | Соотношение сторон |
> |---|---|
> | История, пост Instagram, портрет | 9:16, 4:5, 3:4 |
> | Квадратный пост Facebook, плакат | 1:1, 2:3 |
> | Баннер X, шапка письма, баннер LinkedIn | 3:1, 2:1, 4:1 |
> | Презентация, горизонтальная публикация, фотопечать | 4:3, 5:4, 3:2 |
> | Широкий и панорамный кадр | 16:9, 21:9 |
> 
> Выбор пропорций под площадку определяет форму изображения. Например, возможность подготовить баннер LinkedIn не подтверждает прямую публикацию в LinkedIn.
> 

<a id="src-4-003"></a>

### SRC-4-003 — Как это работает

Источник: [4.md L22–L31](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/4.md#L22-L31) · mapped to §25–53,54–60,125 · status: historical/reference evidence.

> ## Как это работает
> 
> 1. **Ваш товар** — загружаете фото товаров или подключаете магазин/каталог.
> 2. **Направление агента** — выбираете товар и креативное направление (или позволяете агенту рекомендовать). Snew сам занимается промптингом, продакшеном и ревью. Ручной промпт-инжиниринг не нужен.
> 3. **Результаты** — получаете направленные кампанийные сцены. Просматриваете, при необходимости правите на доске (board), затем публикуете одобренные ассеты в магазин и каналы за секунды.
> 
> Агент читает ваш каталог, палитру и календарь. Он может заметить предстоящий пик трафика, товары, которые лучше конвертируют в lifestyle-сценах, или пробелы в креативе — и прийти уже с начатой работой, а не просто с вопросом.
> 
> Вы остаётесь в контроле: всё, что агент набрасывает, попадает на доску, где можно изменить товар, модель, формат или стиль до публикации.
> 

<a id="src-4-004"></a>

### SRC-4-004 — Ключевые возможности

Источник: [4.md L32–L42](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/4.md#L32-L42) · mapped to §25–53,54–60,125 · status: historical/reference evidence.

> ## Ключевые возможности
> 
> - **Без промптов** — выбираете товар и направление, остальное делает Snew.
> - **Направленные креативные стили (Presets)** — большая библиотека стилей, каждый из которых — письменный бриф (не простой фильтр или шаблон). Стиль описывает поведение света, кто в кадре, расстояние камеры, материалы и ограничения. Сотни стилей, откалиброванных по реальным результатам. Направление повторяет решение, которое работает на разных товарах (банка, кроссовки, кольцо), не делая их одинаковыми.
> - **Combine** — комбинируете несколько стилей в единый визуальный язык, верный бренду.
> - **Каталог в масштабе** — превращаете весь каталог товаров в кампанийные изображения, видео и контент.
> - **Креативный интеллект** — Snew учится на вашем бренде, товарах и решениях и рекомендует, что создавать дальше.
> - **Publish** — публикуете одобренные ассеты в магазин и маркетинговые каналы быстро.
> - **Доски и организация** — организуете кампании, редактируете ассеты и управляете процессом.
> - **Видео и контент** — поддерживается генерация изображений, видео и сопутствующего контента.
> 

<a id="src-4-005"></a>

### SRC-4-005 — Изучение бренда и консистентность

Источник: [4.md L43–L48](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/4.md#L43-L48) · mapped to §34–50,68–80,125 · status: historical/reference evidence.

> ## Изучение бренда и консистентность
> 
> Подключаете магазин (например, Shopify) или загружаете каталог. Snew читает товары, цветовую палитру и тон коммуникации, затем применяет это ко всей библиотеке стилей. Кампании выходят в стиле бренда, а не «генерик».
> 
> Агент также учитывает календарь и сигналы эффективности, чтобы проактивно предлагать или начинать релевантный креатив.
> 

<a id="src-5-002"></a>

### SRC-5-002 — 1. Обзор продукта и позиционирование

Источник: [5.md L9–L16](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/5.md#L9-L16) · mapped to §25–53,54–60,125 · status: historical/reference evidence.

> ## 1. Обзор продукта и позиционирование
> 
> **Orior AI** — это облачная платформа на базе генеративного искусственного интеллекта для создания фотореалистичных AI-персонажей, производства UGC-контента (фото и видео) с сохранением полной консистентности внешности и автоматизированной дистрибуции этого контента в социальные сети.
> 
> Сервис позиционируется под слоганом **«The new era of influencing»** (*«Новая эра инфлюенсинга»*) и решает главную проблему традиционного UGC- и бренд-продакшена — высокую стоимость, длительность съёмок и сложность масштабирования. В отличие от базовых генераторов изображений, Orior AI сфокусирован на **идентичности персонажа (Identity Consistency)** и отсутствии «пластикового AI-эффекта», чтобы результаты были неотличимы от реальных фотографий и видео с камеры смартфона.
> 
> ---
> 

<a id="src-5-004"></a>

### SRC-5-004 — 3. Ключевая функциональность

Источник: [5.md L28–L62](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/5.md#L28-L62) · mapped to §25–53,54–60,125 · status: historical/reference evidence.

> ## 3. Ключевая функциональность
> 
> ### 3.1. Создание и консистентность AI-персонажа
> Пользователь может создать собственного персонажа с нуля или выбрать из готовых пресетов. Платформа фиксирует и сохраняет ключевые параметры внешности во всех последующих генерациях:
> * **Face matched** — точное сохранение черт лица;
> * **Hair matched** — консистентность причёски и цвета волос;
> * **Eyes matched** — сохранение цвета и формы глаз;
> * **Style set** — единый стиль одежды и образа;
> * **Jewelry kept** — сохранение аксессуаров и украшений.
> 
> ### 3.2. Генерация фотоконтента
> Платформа предлагает два основных режима создания изображений:
> 1. **Create with a prompt (Генерация по промпту):** описание сцены, позы, освещения и настроения текстом (например, лайфстайл-снимки, уличные фото, кадры в стиле «из галереи телефона»).
> 2. **Create with a reference scene (Генерация по референсу):** точный перенос позы, композиции и обстановки с референсного изображения на созданного персонажа (*Precise Pose Control*).
> 
> ### 3.3. Генерация видеоконтента («See them in motion»)
> Любой сгенерированный результат можно анимировать, сохранив идентичность персонажа. Поддерживаются естественные движения (*natural motion*) и синхронизация губ (*lip sync*). Основные видеоформаты:
> * **Any vibe** — лайфстайл, мода и повседневные сюжеты;
> * **Showcase** — демонстрация сохранённого продукта в руках персонажа на камеру;
> * **Dance** — танцевальные ролики под любой ритм.
> 
> ### 3.4. Библиотека продуктов (Saved Products)
> Пользователи могут сохранять товары своего бренда (от 1 до 50 продуктов в зависимости от тарифа) и органично интегрировать их в фото- и видеогенерации (например, «персонаж держит продукт в уютной спальне при утреннем свете»).
> 
> ### 3.5. Кросс-платформенный постинг и планирование
> Orior AI выступает единым хабом для публикации контента. Пользователь подключает свои аккаунты и публикует или планирует посты в один клик сразу на **6 платформах**:
> * Instagram
> * TikTok
> * X (Twitter)
> * Threads
> * YouTube
> * Snapchat
> 
> ---
> 

<a id="src-6-002"></a>

### SRC-6-002 — 1. Обзор продукта

Источник: [6.md L3–L12](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/6.md#L3-L12) · mapped to §25–53,54–60,125 · status: historical/reference evidence.

> ## 1. Обзор продукта
> 
> **Snew** (`snew.ai`) — это ИИ-платформа, позиционирующая себя как **автономная креативная команда для e-commerce** (*Autonomous Creative Team for E-commerce*). Сервис превращает обычные фотографии товаров (вплоть до снимков на смартфон) в готовые к публикации рекламные кампании: изображения, видео и маркетинговый контент, полностью соответствующие визуальному стилю бренда.
> 
> * **Официальный сайт:** [https://snew.ai](https://snew.ai)
> * **Компания-разработчик:** Superskills LLC (США, Кэти, Техас; контакт: `contact@snew.ai`)
> * **Основатель:** JP Silva (экс-Huge, Webflow; официальный партнер Webflow и Framer)
> 
> ---
> 

<a id="src-6-004"></a>

### SRC-6-004 — 3. Ключевые функциональные возможности

Источник: [6.md L26–L42](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/6.md#L26-L42) · mapped to §25–53,54–60,125 · status: historical/reference evidence.

> ## 3. Ключевые функциональные возможности
> 
> 1. **No Prompts (Работа без промптов)**
>    Пользователь выбирает продукт и желаемый стиль. Весь цикл — составление промптов, постановку света, кастинг, кадрирование, подбор реквизита, генерацию и первичную проверку качества (review) — Snew берет на себя.
> 2. **Catalog (Масштабирование на весь каталог)**
>    Возможность массово преобразовывать весь ассортимент интернет-магазина в готовые рекламные изображения, видео и контент для разных каналов.
> 3. **Presets / Style Library (Библиотека режиссированных стилей)**
>    Кураторская библиотека готовых креативных направлений, адаптированных под конкретные товарные категории и задачи рекламных кампаний. В каждом пресете заранее продуманы свет, композиция, модели и окружение.
> 4. **Combine (Комбинирование стилей)**
>    Инструмент для объединения нескольких креативных стилей в единый уникальный визуальный язык, который остается верным ДНК конкретного бренда.
> 5. **Creative Intelligence (Креативный интеллект)**
>    Аналитический модуль, который обучается на данных бренда, характеристиках товаров и прошлых решениях пользователя (какие креативы были утверждены), чтобы проактивно рекомендовать, какой контент стоит создать следующим.
> 6. **Publish (Мгновенная публикация)**
>    Прямая отправка утвержденных визуальных материалов в подключенный интернет-магазин и маркетинговые каналы за считанные секунды.
> 
> ---
> 

<a id="src-6-005"></a>

### SRC-6-005 — 4. Как работает сервис (User Flow)

Источник: [6.md L43–L51](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/6.md#L43-L51) · mapped to §25–53,54–60,125 · status: historical/reference evidence.

> ## 4. Как работает сервис (User Flow)
> 
> 1. **Подключение и обучение на бренде:** Пользователь подключает свой интернет-магазин или загружает каталог товаров. Snew автоматически считывает особенности продуктов, фирменную цветовую палитру и тональность бренда.
> 2. **Выбор товара и направления:** Из каталога выбирается нужный SKU (или группа товаров) и подходящий стиль из библиотеки пресетов.
> 3. **Автономный продакшн:** Платформа генерирует рекламные сцены (фото и видео), соблюдая масштаб товара, физику материалов, освещение и стиль бренда.
> 4. **Утверждение и публикация:** Пользователь выбирает лучшие варианты и в один клик публикует их на витрине магазина или в рекламных каналах.
> 
> ---
> 

<a id="src-7-004"></a>

### SRC-7-004 — 3. Ключевые возможности

Источник: [7.md L25–L60](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/7.md#L25-L60) · mapped to §25–53,54–60,125 · status: historical/reference evidence.

> ## 3. Ключевые возможности
> 
> ### Создание персонажа
> - Из 1–3 фото реального лица (создание персонажа из своих фото — бесплатно).
> - Из готовых пресетов.
> - Точный контроль: Face matched, Hair matched, Eyes matched, Style set, Jewelry kept.
> - Поддержка до 30 персонажей (в зависимости от тарифа).
> 
> ### Генерация изображений
> - По текстовому промпту (детальное описание позы, сцены, стиля).
> - По референс-сцене / фото (точное копирование позы, ракурса и окружения).
> - Product placement — вставка любого продукта в руки персонажа.
> - Разрешения: 1K, 2K, 4K.
> - Стоимость: 1 кредит (1K/2K), 2 кредита (4K).
> 
> ### Генерация видео
> - Превращение любого изображения в видео с тем же лицом («same face, now alive»).
> - Natural motion + lip-sync.
> - 7 различных видео-движков: Veo 3, Kling 3.0, MiniMax H3, Seedance и другие.
> - Любой вайб: lifestyle, fashion, dance, product showcase и т.д.
> - Цена зависит от модели, длины и разрешения.
> 
> ### Публикация и планирование
> - One-click posting на Instagram, X, TikTok, Threads, YouTube и Snapchat.
> - Встроенный content calendar и scheduling.
> - Unlimited post sharing на платных тарифах.
> - Стоимость публикации: 1 кредит за платформу (3 кредита за пост в X с ссылкой).
> 
> ### Дополнительные возможности
> - Сохранение продуктов (до 50 на Agency).
> - Параллельные генерации (до 10).
> - API и MCP-доступ на всех тарифах (включая Free).
> - Интеграция с AI-агентами (Claude, ChatGPT, Grok Bot и др.).
> 
> ---
> 

<a id="src-7-005"></a>

### SRC-7-005 — 4. Как это работает

Источник: [7.md L61–L75](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/7.md#L61-L75) · mapped to §25–53,54–60,125 · status: historical/reference evidence.

> ## 4. Как это работает
> 
> 1. **Создаёте персонажа** (из фото или пресета) — бесплатно.
> 2. **Генерируете контент**:
>    - Пишете промпт или загружаете референс.
>    - Получаете фотореалистичное изображение с идеальным лицом.
>    - При желании превращаете в видео.
> 3. **Публикуете** напрямую из платформы или через AI-агента.
> 4. **Масштабируете**: один персонаж → бесконечный контент для всех платформ.
> 
> Альтернативный сценарий через MCP:
> > «Сделай 3 UGC-фото моего персонажа в стиле lifestyle и запланируй их на завтра в 9:00 в Instagram и TikTok» — агент сам создаёт и публикует.
> 
> ---
> 

## Monetization & unit economics

<a id="src-1-006"></a>

### SRC-1-006 — 05. Позиционирование и ценностное предложение

Источник: [1.md L73–L90](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/1.md#L73-L90) · mapped to §23–24,79–80,111–115 · status: historical/reference evidence.

> ## 05. Позиционирование и ценностное предложение
> 
> **Категория:** AI-powered commerce platform / платформа AI-коммерции для малого бизнеса.
> 
> **Позиционирование:** для предпринимателей, которые хотят продавать товары онлайн без лишней технической сложности, TEZSOT объединяет путь от фотографии товара до рекламных материалов, продающей страницы и оплаты. В отличие от набора отдельных инструментов, TEZSOT проектирует единый последовательный сценарий.
> 
> **УТП (целевое):** один товар, одна понятная последовательность действий, одна система для подготовки и запуска продажи.
> 
> | Альтернатива | Что обычно решает | Отличие целевой концепции TEZSOT |
> |---|---|---|
> | AI-генератор изображений | Визуальный контент | Контент становится частью сценария продажи |
> | Конструктор сайтов | Публикация страниц | Страница готовится вокруг конкретного товара |
> | Платёжная ссылка | Приём оплаты | Оплата связывается с товаром и продвижением |
> | Рекламный кабинет | Настройка рекламной кампании | Упрощённый интерфейс с утверждением бюджета продавцом |
> | Переписки в соцсетях | Контакт с клиентом | Более структурированный путь к заказу и оплате |
> 
> Это сравнение категорий, а не доказанное превосходство над конкретными конкурентами. Не использовать формулировки «единственный», «первый в мире» или «лучше всех» без исследования.
> 

<a id="src-1-009"></a>

### SRC-1-009 — 08. Бизнес-модель

Источник: [1.md L129–L143](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/1.md#L129-L143) · mapped to §23–24,79–80,111–115 · status: historical/reference evidence.

> ## 08. Бизнес-модель
> 
> **Принятая продуктовая концепция:** первый товар без подписки, комиссия с продажи; дополнительные товары — платная подписка. Точные ставки, лимиты, тарифы и периодичность пока не утверждены.
> 
> | Источник выручки | Статус |
> |---|---|
> | Комиссия с успешной продажи | Базовая концепция; размер и условия не утверждены |
> | Подписка для дополнительных товаров | Базовая концепция; тарифы и лимиты не утверждены |
> | Дополнительные AI-кредиты / пакеты контента | Гипотеза для проверки |
> | Управление рекламой / рекламные сервисы | Гипотеза; требует технических и коммерческих согласований |
> 
> Рекламный бюджет не является бесплатным. Его следует отделять от подписки, комиссии TEZSOT, платёжных сборов и стоимости дополнительных сервисов. Нельзя обещать бесплатную рекламу, отсутствие комиссий или гарантированную окупаемость.
> 
> **Базовый оффер для тестирования:** первый товар без подписки. Комиссия при продаже; остальные условия сообщаются до подтверждения операции.
> 

<a id="src-2-010"></a>

### SRC-2-010 — 8. Тарифы, кредиты и бюджет

Источник: [2.md L218–L284](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/2.md#L218-L284) · mapped to §23–24,79–80,111–115 · status: historical/reference evidence.

> ## 8. Тарифы, кредиты и бюджет
> 
> Orior сочетает подписку и оплату отдельных действий внутренними кредитами. План определяет размер ежемесячного начисления, количество сохранённых объектов и число одновременных задач. Дополнительные кредиты можно купить пакетом. Покупка пакета на Free даёт баланс для генераций, но не открывает публикацию в соцсети.
> 
> ### Подписки на сайте
> 
> Суммы сверены в переключателе Monthly / Yearly на [странице тарифов](https://www.oriorai.com/pricing). При оплате за год списывается вся годовая сумма. Экономия относительно двенадцати помесячных платежей составляет два ежемесячных платежа, или около 17%.
> 
> | План | За месяц | За год | В месяц при оплате за год | Кредиты в месяц | Персонажи | Товары |
> | --- | ---: | ---: | ---: | ---: | ---: | ---: |
> | Free | €0 | — | — | На сайте начисление не обещано | 1 | 1 |
> | Creator | €15 | €150 | €12,50 | 60 | 3 | 5 |
> | Influencer | €39 | €390 | €32,50 | 250 | 10 | 20 |
> | Agency | €99 | €990 | €82,50 | 750 | 30 | 50 |
> 
> Для бесплатного аккаунта сайт обещает первого персонажа без карты. В [сравнительной статье Orior](https://www.oriorai.com/blog/orior-ai-vs-openart-comparison) для Free указано отсутствие включённых кредитов и упомянут пакет от €9 за 30 кредитов. В описании приложения для iPhone фигурируют три кредита в месяц. Для веб-бюджета разумно принять нулевое бесплатное начисление. Цены магазина приложений зависят от региона.
> 
> ### Лимиты зависят от способа работы
> 
> | План | Одновременно по веб-тарифу | Одновременно через API | Запросов API в минуту на ключ | Включённые социальные аккаунты на рабочее пространство |
> | --- | ---: | ---: | ---: | ---: |
> | Free | 1 | 2 | 30 | Публикация недоступна |
> | Creator | 1 | 4 | 60 | 2 |
> | Influencer | 10 | 10 | 120 | 5 |
> | Agency | 10 | 20 | 240 | 15 |
> 
> Отдельные значения опубликованы в [таблице ограничений API](https://www.oriorai.com/developers/limits). Число запросов в минуту включает служебные обращения. Оно не равно количеству готовых роликов. Ориентиры Orior по времени выполнения — 60–90 секунд для фото по тексту, около 1,5–2 минут для кадра с персонажем и сценой, 1–6 минут для видео. Под нагрузкой ожидание увеличивается. Это оценки поставщика без гарантии срока.
> 
> ### За что списываются кредиты
> 
> | Операция | Интерфейс Orior | API и MCP |
> | --- | --- | --- |
> | Фотография 1K или 2K | 1 кредит | 2 кредита |
> | Фотография 4K | 2 кредита | 3 кредита |
> | Видео | Зависит от параметров | См. [таблицу моделей](#video). Стартовый кадр может добавить 0–4 кредита |
> | Социальный пост | В платных планах заявлено неограниченное число публикаций | 1 кредит за площадку, для X со ссылкой — 3 кредита |
> | Дополнительный аккаунт сверх лимита | Условия в открытой таблице не уточнены | При подключении через API списывается 50 кредитов сразу и каждые 30 дней |
> 
> По [тарифам API](https://www.oriorai.com/developers/pricing) сохранение персонажа из фотографий и создание товара бесплатны. Персонаж из каталога через API стоит 2 кредита. Проверка цены, чтение данных, загрузка файлов и уведомления о событиях не расходуют кредиты. Приложение и интеграции используют общий баланс. Сначала расходуются кредиты подписки, затем купленные отдельно.
> 
> Формула «вдвое дороже» даёт лишь ориентир. Например, изображение 4K через API стоит 3 кредита при цене 2 в приложении. Для точной сметы используется бесплатный запрос `POST /quote`. В ответе доступны цены для интеграции и приложения.
> 
> ### Пример бюджета для одной кампании
> 
> В примере из [раздела 2](#journey) персонаж и товар уже сохранены. Два социальных аккаунта подключены в пределах тарифа. Один из четырёх снимков передаётся в видео как готовый стартовый кадр без повторной композиции. Карусель и видео выходят в Instagram и TikTok. Все действия выполняются через API или MCP.
> 
> | Статья | Расчёт | Кредиты |
> | --- | ---: | ---: |
> | Четыре фотографии 2K | 4 × 2 | 8 |
> | Один ролик Veo 3 Fast, 8 секунд, 1080p | 1 × 8 | 8 |
> | Карусель на двух площадках | 2 × 1 | 2 |
> | Ролик на двух площадках | 2 × 1 | 2 |
> | **Итого** | **8 + 8 + 2 + 2** | **20** |
> 
> При бюджете Creator в 60 кредитов помещаются три такие серии без дополнительных попыток и других расходов. Если каждую фотографию приходится делать дважды и ролик тоже переснимать, одна серия обойдётся в **36 кредитов**. Если вместо Veo 3 Fast выбрать Seedance 2.5 на 8 секунд в 1080p и обойтись одной попыткой, сумма составит **56 кредитов**.
> 
> Для оценки себестоимости важна доля принятых материалов. В первом сценарии при полном расходовании Creator на три одинаковые серии стоимость одной по подписке составит €5. Это расчёт распределения месячной платы. Отдельной продажи такой серии за €5 сервис не предлагает.
> 
> ### Ошибки и возвраты
> 
> - При принятии запроса API резервирует стоимость задачи. Если задача завершилась технической ошибкой или была отменена в очереди, кредиты возвращаются автоматически.
> - Заблокированный до запуска запрос не оплачивается. Удаление успешно созданного, но не понравившегося результата не возвращает кредиты.
> - При ошибке размещения возвращается стоимость неудавшихся направлений. Если оплатить дополнительный аккаунт не удалось, публикация через API в этот профиль приостанавливается.
> - Возврат внутренних кредитов отличается от возврата денег за подписку. По [условиям Orior](https://www.oriorai.com/terms), платежи за сервис, как правило, не возвращаются, кроме предусмотренных законом случаев.
> 
> <a id="integrations"></a>
> 

<a id="src-2-013"></a>

### SRC-2-013 — 11. Как оценить пригодность для проекта

Источник: [2.md L360–L380](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/2.md#L360-L380) · mapped to §23–24,79–80,111–115 · status: historical/reference evidence.

> ## 11. Как оценить пригодность для проекта
> 
> **Наибольшая практическая ценность** возникает, когда одни и те же герои и товары возвращаются из выпуска в выпуск. Новый сюжет можно собрать из уже сохранённых элементов. Для команды это упрощает повторное производство, а для разработчика даёт возможность связать каталог товаров, генерацию и расписание через идентификаторы.
> 
> Сложнее оценить пригодность для задач, где критичны точное воспроизведение мелкой типографики, непрерывность длинной сцены, реальный опыт покупателя или конкретное произношение. Эти требования стоит проверять на материалах конкретного проекта до оплаты большого объёма работ.
> 
> ### Небольшой пилот перед регулярным выпуском
> 
> | Что проверить | Как провести пробу | Что зафиксировать |
> | --- | --- | --- |
> | Узнаваемость | Сделать портрет, профиль, общий план и кадр при другом свете | В скольких кадрах герой узнаваем без исправлений |
> | Точность товара | Сравнить кадры с исходником, включая зеркальный ракурс и предмет в руке | Ошибки логотипа, формы, масштаба и положения пальцев |
> | Непрерывность движения | На одном утверждённом кадре сравнить два варианта короткого видео | Сохранились ли лицо и предмет при повороте, сколько попыток потребовалось |
> | Локализация | Проверить короткую реплику с носителем языка | Ударения, интонация, совпадение речи и движений губ |
> | Доставка | Подготовить тестовый пост для разрешённых аккаунтов, проверить превью, время и результат каждой площадки | Кадрирование, подпись, маркировка, фактический выход и доступность ссылки |
> | Экономика | Записать все затраты на серию, включая отклонённые командой варианты | Кредиты на один принятый материал и время ручной доработки |
> 
> Полезно вести две метрики отдельно. **Доля пригодных результатов** равна числу утверждённых материалов, делённому на число завершённых генераций соответствующего типа. Чтобы узнать **стоимость принятого материала**, вычтите возвраты из общего расхода кредитов на серию и разделите остаток на число утверждённых результатов. Расходы на публикацию лучше учитывать отдельно, чтобы смена количества площадок не искажала сравнение моделей.
> 
> <a id="evidence"></a>
> 

<a id="src-3-009"></a>

### SRC-3-009 — 8. Подписка и расход кредитов

Источник: [3.md L153–L179](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/3.md#L153-L179) · mapped to §23–24,79–80,111–115 · status: historical/reference evidence.

> ## 8. Подписка и расход кредитов
> 
> Цены в долларах США из англоязычной версии [Pricing](https://snew.ai/pricing?lang=en) на дату обзора. В режиме годовой оплаты сайт показывает эквивалент за месяц.
> 
> | Параметр | Starter | Pro |
> |---|---:|---:|
> | При помесячной оплате | $35 в месяц | $99 в месяц |
> | При выборе годовой оплаты | $31 в месяц | $79 в месяц |
> | Кредиты ежемесячно | 2 000 | 5 000 |
> | Creative Agent, библиотека и коллекции стилей | Включены | Включены |
> | Подключения и бренды | 1 магазин | Всё из Starter, до 5 брендов |
> | Публикация в магазин и Instagram | В карточке не указана | Указана |
> 
> **Сколько материалов получится.** Для Starter сайт приводит ориентиры порядка 330 изображений или 65 видео. Это оценки расхода одного баланса. Их нельзя складывать. При этом генерация видео отдельно перечислена в Pro, а доступные видеорежимы Starter не уточнены. При выборе подписки для роликов стоит проверить доступность нужного режима, длительность и стоимость операции.
> 
> **Годовая скидка.** Переключатель обещает два месяца бесплатно. Буквальная оплата десяти месяцев по обычной ставке дала бы $350 и $990 за год. Пересчёт отображаемых годовых ставок на 12 месяцев даёт $372 и $948 соответственно. Это арифметическое сравнение. Фактическую сумму и условия продления нужно смотреть при оформлении.
> 
> **Бесплатный старт и отмена.** Сайт приглашает начать бесплатно. Размер стартового баланса, срок его действия, перенос остатка и условия использования бесплатных результатов в изученных материалах не зафиксированы. По данным FAQ отменить подписку можно в настройках аккаунта. Правила возврата зависят от условий покупки.
> 
> ### Как оценивать бюджет кампании
> 
> В открытой форме пресета *Fragrance — Integrated Flower* для кадра 1:1 без загруженного файла отображались **6 кредитов для HD, 10 для 2K и 6 для 4K**. Необычное значение для 4K сохранялось при повторной проверке формы. Это предварительные значения одного пресета. Фактического списания не было. [Условия сервиса](https://snew.ai/terms?lang=en) связывают расход с моделью, типом операции, разрешением и длительностью.
> 
> Допустим, для 20 товаров нужно сравнить по три сцены и сделать по две попытки на сцену. Это 120 генераций. При условной цене 6 кредитов за попытку потребуется **720 кредитов**, или 36% месячного баланса Starter. Если к публикации подойдут 30 кадров, каждый принятый кадр в среднем обойдётся в 24 кредита. Для планирования важна именно стоимость принятого материала с учётом повторов.
> 
> После сбоя Snew рекомендует сначала проверить статус и историю операции. Повторная генерация может привести к новому списанию. Обращения по поводу баланса рассматриваются по записям операций.
> 

<a id="src-3-011"></a>

### SRC-3-011 — 10. Как оценить пригодность для магазина

Источник: [3.md L191–L205](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/3.md#L191-L205) · mapped to §23–24,79–80,111–115 · status: historical/reference evidence.

> ## 10. Как оценить пригодность для магазина
> 
> Snew особенно полезен, когда команда регулярно проверяет новые идеи на одном ассортименте. Наиболее подробно в открытом продукте проработан путь от фотографии к рекламному изображению. Если важны точная передача конструкции, размер, посадка или подтверждение свойств, для контроля потребуется реальный образец либо проверенная фотография.
> 
> Для пилота можно выбрать несколько разных по сложности товаров, например однотонную футболку, флакон с мелкой надписью и украшение с несколькими камнями. Для каждого подготовить предметный кадр и сюжет с человеком. До начала работы стоит определить, какие ошибки сразу исключают публикацию.
> 
> | Показатель | Как считать | Какое решение помогает принять |
> |---|---|---|
> | Доля принятых изображений | Число одобренных кадров разделить на число созданных | Для каких категорий результат стабилен |
> | Кредиты на принятый кадр | Все потраченные кредиты разделить на число одобренных кадров | Какой объём подписки нужен с учётом переделок |
> | Время до публикации | От добавления товара до одобрения с учётом ретуши и проверки | Ускорился ли выпуск относительно привычного процесса |
> | Ошибки в товаре | Отдельно считать искажения текста, цвета, формы и комплектации | Где нужны другие исходники, ручная обработка или реальная съёмка |
> 
> Это предложенные критерии оценки продукта. В изученных источниках Snew не приводит результатов такого теста. Влияние на продажи стоит измерять отдельно по данным магазина и рекламных площадок.
> 

<a id="src-4-002"></a>

### SRC-4-002 — Основное ценностное предложение

Источник: [4.md L10–L21](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/4.md#L10-L21) · mapped to §23–24,79–80,111–115 · status: historical/reference evidence.

> ## Основное ценностное предложение
> 
> Каждому онлайн-бренду постоянно нужны новые визуалы: новый ракурс для запуска, свежая сцена для сезонной кампании или адаптированные форматы под разные каналы. Традиционный продакшен дорогой и медленный — нужно планировать студию, моделей, локации и ретушеров под товар, который часто уже отправлен на склад.
> 
> Snew схлопывает этот цикл:
> 
> - Вы загружаете фотографии товаров, которые уже есть (даже с телефона).
> - Snew приносит профессиональное направление (свет, кастинг, кадрирование, пропсы и финиш), заранее проработанное людьми, которые снимают для жизни.
> - Автономные агенты, понимающие ваш бренд, выполняют направление и отдают готовые к публикации ассеты.
> 
> Результат — кампанийный контент, который помогает продавать больше, создаётся быстро и остаётся в стиле бренда.
> 

<a id="src-4-006"></a>

### SRC-4-006 — Категории и сценарии использования

Источник: [4.md L49–L67](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/4.md#L49-L67) · mapped to §23–24,79–80,111–115 · status: historical/reference evidence.

> ## Категории и сценарии использования
> 
> Snew поддерживает кампании для разных типов магазинов со специализированными библиотеками стилей:
> 
> | Категория          | Фокус                                                                 | Примерно стилей |
> |--------------------|-----------------------------------------------------------------------|-----------------|
> | Fashion            | Одежда на теле, editorial-свет, лукбук до съёмки                     | Множество (Asymmetric Crouch, Summer Cool Girl, Mirror Selfie и др.) |
> | Beauty             | Кожа, текстура и свет; упаковка в момент использования на лицах/руках | ~41             |
> | Fragrance          | Направленный свет, блики, мир, построенный от флакона                | ~15             |
> | Food & Drink / Beverages | Аппетитность, упаковка в руке, моменты на столе, открытие          | ~23             |
> | Jewelry            | Специализированная подача ювелирных изделий                          | —               |
> | Supplements        | —                                                                     | —               |
> | Eyewear            | —                                                                     | —               |
> | Footwear           | —                                                                     | —               |
> 
> **Пример для Fashion:** бренды одежды и мультибрендовые магазины, которым нужен кампанийный контент к каждому дропу, а не раз в сезон. Товары: футболки, платья, деним, трикотаж, верхняя одежда, сеты и полные образы — на модели или на ghost mannequin.
> 
> Если вы продаёте то, что можно сфотографировать, в библиотеке уже есть подходящая категория.
> 

<a id="src-4-009"></a>

### SRC-4-009 — Ценообразование и планы

Источник: [4.md L82–L90](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/4.md#L82-L90) · mapped to §23–24,79–80,111–115 · status: historical/reference evidence.

> ## Ценообразование и планы
> 
> - Доступен бесплатный старт («Get started for free»).
> - Платные планы — помесячно или на год (при оплате за год — два месяца бесплатно).
> - Отмена в любой момент из настроек аккаунта — без звонков и форм.
> - Кредитная модель: кредиты — единицы использования сервиса. Расход зависит от модели, длительности, разрешения и операции. Стоимость показывается перед подтверждением генерации.
> - Подписки и пакеты кредитов доступны как отдельные покупки.
> - Оператор: **Superskills LLC** (США; 5034 Royal Amber Ln, Katy, TX 77493).
> 

<a id="src-5-006"></a>

### SRC-5-006 — 5. Тарифная сетка и модель монетизации

Источник: [5.md L81–L101](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/5.md#L81-L101) · mapped to §23–24,79–80,111–115 · status: historical/reference evidence.

> ## 5. Тарифная сетка и модель монетизации
> 
> Сервис работает по модели **Freemium** с ежемесячной или годовой подпиской (при оплате за год действует скидка **17%**), а также поддерживает докупку пакетов кредитов. Оплата обрабатывается через **Stripe**.
> 
> | Параметр | Free | Creator | Influencer | Agency |
> | :--- | :--- | :--- | :--- | :--- |
> | **Стоимость (в месяц)** | €0 | **€15 / мес** | **€39 / мес** | **€99 / мес** |
> | **Кредиты в месяц** | Базовый доступ | 60 кредитов | 250 кредитов | 750 кредитов |
> | **Количество персонажей** | 1 | 3 | 10 | 30 |
> | **Сохранённые продукты** | 1 | 5 | 20 | 50 |
> | **Параллельные генерации** | 1 | 1 | 10 | 10 |
> | **Подключение соцсетей и постинг** | — | Безлимитный шеринг | Безлимитный шеринг | Безлимитный шеринг |
> | **Доступ к API и MCP** | Да | Да | Да | Да |
> 
> ### Особенности биллинга кредитов (API и MCP):
> * При работе через API или MCP-агентов кредиты списываются с общего баланса по API-тарифам (до 2x от стоимости генерации в веб-приложении).
> * Публикация поста через агента/API стоит **1 кредит за платформу** (или **3 кредита** за пост в X со ссылкой).
> * **Защита от сбоев:** если генерация или публикация завершились ошибкой, списанные кредиты автоматически возвращаются на баланс.
> 
> ---
> 

<a id="src-5-008"></a>

### SRC-5-008 — 7. Типовые сценарии использования (Use Cases)

Источник: [5.md L110–L116](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/5.md#L110-L116) · mapped to §23–24,79–80,111–115 · status: historical/reference evidence.

> ## 7. Типовые сценарии использования (Use Cases)
> 
> 1. **UGC-фотосеты для соцсетей:** быстрая генерация серии естественных снимков «как на камеру смартфона» для наполнения ленты.
> 2. **Продуктовые интеграции (Product-in-Hand):** демонстрация физического товара (косметики, гаджетов, одежды) в руках AI-амбассадора в нужных интерьерах.
> 3. **Короткие вертикальные видео:** создание Reels, TikTok и Shorts с демонстрацией продукта или трендовыми танцами.
> 4. **Серийный контент (Travel / Lifestyle):** помещение одного и того же персонажа в разные города и локации для поддержания вовлечённости аудитории.
> 5. **Автоматизированный контент-завод через AI-агентов:** полная делегация рутины по созданию и планированию постов ассистенту в Claude или ChatGPT через MCP.

<a id="src-6-003"></a>

### SRC-6-003 — 2. Проблема и ценностное предложение (Value Proposition)

Источник: [6.md L13–L25](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/6.md#L13-L25) · mapped to §23–24,79–80,111–115 · status: historical/reference evidence.

> ## 2. Проблема и ценностное предложение (Value Proposition)
> 
> ### Проблема рынка
> Интернет-магазины и D2C-бренды постоянно нуждаются в большом объеме качественного визуального контента для карточек товаров, соцсетей и рекламных кампаний. Классический продакшн требует аренды студий, найма фотографов, моделей, стилистов и ретушеров — это дорого и долго. В то же время стандартные ИИ-генераторы требуют сложного промпт-инжиниринга, часто выдают «шаблонные» результаты и плохо удерживают консистентность бренда.
> 
> ### Решение Snew
> Snew заменяет традиционный продакшн и сложные генераторы единым автономным пайплайном:
> * **Без фотостудии:** достаточно загрузить имеющиеся фото товаров (даже снятые на телефон).
> * **Без промптов (No-Prompt UX):** пользователю не нужно писать текстовые запросы — достаточно выбрать товар и креативное направление.
> * **Полное соответствие бренду (On-Brand):** система изучает палитру, тональность и специфику каталога, применяя их ко всем генерациям.
> 
> ---
> 

<a id="src-7-007"></a>

### SRC-7-007 — 6. Тарифы и кредиты

Источник: [7.md L88–L122](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/7.md#L88-L122) · mapped to §23–24,79–80,111–115 · status: historical/reference evidence.

> ## 6. Тарифы и кредиты
> 
> ### Бесплатный план
> - 1 персонаж
> - 1 сохранённый продукт
> - 1 генерация одновременно
> - API + MCP доступ
> - Создание изображений и видео — только за кредиты (нужно купить credit pack)
> 
> ### Платные планы (месячная оплата, есть годовая со скидкой 17%)
> 
> | План       | Цена     | Кредиты/мес | Персонажи | Продукты | Параллельные генерации | Особенности                  |
> |------------|----------|-------------|-----------|----------|------------------------|------------------------------|
> | **Creator**    | €15/мес | 60         | 3        | 5       | 1                     | Соцсети + unlimited posting |
> | **Influencer** | €39/мес | 250        | 10       | 20      | 10                    | То же + больше объёма       |
> | **Agency**     | €99/мес | 750        | 30       | 50      | 10                    | Для команд и агентств       |
> 
> **Важно про кредиты:**
> - 1 изображение (1K/2K) = 1 кредит, 4K = 2 кредита.
> - Видео — зависит от модели, длины и разрешения.
> - При неудачной генерации кредиты возвращаются.
> - Кредиты плана не переносятся, купленные credit packs — да.
> - API и MCP тратят кредиты по API-ценам (до 2× от цены в приложении).
> 
> Также доступны **Credit Packs** (одноразовые пакеты кредитов).
> 
> ### Специальный продукт: UGC Kit
> - 300 вертикальных reaction-клипов (1080p, без водяного знака, 2–5 сек).
> - 5 AI-креаторов.
> - 7 типов реакций (от шока до смеха).
> - Lifetime access.
> - Цена: €39 (первые 50 человек) + включённый Influencer-план. Позже — €99 (Agency).
> 
> ---
> 

## Distribution, integrations & operations

<a id="src-1-010"></a>

### SRC-1-010 — 09. Партнёрская стратегия

Источник: [1.md L144–L154](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/1.md#L144-L154) · mapped to §51–53,88–90,107,125 · status: historical/reference evidence.

> ## 09. Партнёрская стратегия
> 
> | Направление | Целевой сценарий | Статус |
> |---|---|---|
> | Meta / Instagram / Facebook | Marketing API, запуск рекламы с авторизацией клиента | План; нет подтверждённой интеграции или статуса Meta Partner |
> | Click | Приём локальной оплаты, потенциальное сотрудничество | Кандидат; партнёрство не подтверждено |
> | Рекламные агентства | Подключение рекламодателей, локальный биллинг и поддержка | Направление переговоров |
> | Telegram | Распространение ссылок и материалов | Целевой канал; автоматический запуск Telegram Ads не подтверждён |
> 
> Не использовать логотипы партнёров так, чтобы создать впечатление официального соглашения. Нельзя заявлять о действующем Meta Partnership, интеграции Click или оплате рекламы в UZS до получения подтверждения.
> 

<a id="src-2-004"></a>

### SRC-2-004 — 2. Путь от идеи до публикации

Источник: [2.md L46–L72](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/2.md#L46-L72) · mapped to §51–53,88–90,107,125 · status: historical/reference evidence.

> ## 2. Путь от идеи до публикации
> 
> Рассмотрим пример вымышленного бренда термокружек в Ташкенте. Команде нужны карусель из четырёх кадров и восьмисекундный вертикальный ролик с одной ведущей для Instagram и TikTok.
> 
> | Шаг | Действие команды | Результат и проверка |
> | --- | --- | --- |
> | 1. Начать работу | На сайте выбрать **Start creating**. При проверке форма предлагала Apple и Google, а также ввод реферального кода | Аккаунт для хранения персонажей, материалов и баланса |
> | 2. Создать ведущую | Выбрать готовый образ или загрузить разрешённые портреты одной взрослой модели | Сохранённый профиль. Сравнить лицо анфас и в повороте |
> | 3. Добавить товар | Загрузить общий вид кружки, снимок крышки и ракурс с логотипом | Карточка товара, которую можно использовать повторно |
> | 4. Сделать пробный кадр | Выбрать ведущую и кружку, описать утреннюю сцену у окна, задать 9:16 и 2K | Проверить, виден ли логотип, как рука держит кружку и совпадает ли цвет |
> | 5. Собрать серию | Добавить ещё три сцены, сохранив одежду и освещение с помощью референсов | Четыре кадра для карусели. Один из них становится стартовым кадром видео |
> | 6. Оживить кадр | Передать готовое изображение и описать одно движение на восемь секунд | Ведущая поднимает кружку. Проверить пальцы, форму крышки и логотип в движении |
> | 7. Подготовить выпуск | Выбрать привязанные профили, проверить подписи, маркировку ИИ и местное время | Отдельные публикации для карусели и ролика, каждая с двумя площадками |
> | 8. Проверить доставку | Открыть результаты по каждой сети и сохранить ссылки | При частичном сбое повторить только неудавшееся размещение |
> 
> **Пример запроса для фотографии**
> 
> > Вертикальный кадр с телефона, раннее утро в квартире в Ташкенте. Ведущая стоит у кухонного окна в светлой рубашке. Держит сохранённую термокружку на уровне груди, логотип обращён к камере. Мягкий боковой свет. Ведущая смотрит на кружку. Оставь свободное место сверху для заголовка.
> 
> **Пример запроса для видео из выбранного кадра**
> 
> > Сохрани исходную композицию. Ведущая медленно поднимает кружку, смотрит в объектив и улыбается. Этикетка всё время обращена к зрителю. Камера почти неподвижна. Один непрерывный план без смены фона.
> 
> Второй запрос описывает движение. Внешность, положение рук и композицию уже задаёт выбранный кадр. Если на нём искажён логотип, выгоднее исправить фотографию до запуска видео. [В разделе 8](#pricing) рассчитан бюджет этого примера.
> 
> <a id="assets"></a>
> 

<a id="src-2-008"></a>

### SRC-2-008 — 6. Планирование и социальные сети

Источник: [2.md L172–L201](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/2.md#L172-L201) · mapped to §51–53,88–90,107,125 · status: historical/reference evidence.

> ## 6. Планирование и социальные сети
> 
> ### От контент-плана до выхода поста
> 
> В [описании приложения для iPhone](https://apps.apple.com/us/app/orior-studio-ai-photo-video/id6760935946) заявлен AI Content Planner. Он помогает составить календарь на неделю, подготовить запросы для генерации, подписи и хештеги. Для фактической отправки нужны подключённый социальный аккаунт и платная подписка.
> 
> Пользователь связывает аккаунт с персонажем через экран авторизации соответствующей сети. Согласно API, одному персонажу доступно по одному профилю каждой сети. Связь, созданная в приложении, доступна и интеграции. Общий лимит подключений действует на рабочее пространство.
> 
> Подготовив материалы, автор выбирает площадки и параметры поста. Можно опубликовать сразу или задать время. Через API отложенный пост создаётся минимум за пять минут до выхода, с указанием часового смещения. Например, для 19:00 по Ташкенту используется смещение `+05:00`. Кредиты за отложенную публикацию списываются при постановке в расписание.
> 
> ### Ограничения встроенного канала публикации
> 
> Ниже приведены правила [интеграции Orior](https://www.oriorai.com/developers/social). У собственных приложений соцсетей могут быть другие возможности. В один пост через API передают одно видео либо набор изображений.
> 
> | Площадка | Фото в одном посте | Видео через Orior | Подпись, символов | Особенности |
> | --- | --- | --- | ---: | --- |
> | Instagram | 1–10 | Reel, лента или история, до 60 мин по документации | 2 200 | Соавторы, отметки пользователей, выбор обложки по времени |
> | TikTok | 4–10 | До 10 мин | 2 200 | Комментарии, дуэты, Stitch, музыка и маркировка ИИ |
> | YouTube | 1–10, запись сообщества | Short до 60 с | 5 000 | Заголовок, видимость и указание детской аудитории |
> | Threads | 1–10 | До 5 мин | 500 | При совместной отправке проверить длину подписи |
> | X | 1–4 | До 2 мин 20 с | 280 | Ссылка в подписи увеличивает цену отправки через API |
> 
> **Совместимость форматов.** Для отправки одной фотоподборки сразу во все пять направлений через API формально подходят ровно четыре изображения. Это минимум TikTok и максимум X. Для общей подписи ориентиром служит лимит X. Если текст длиннее, Orior может его обрезать. Изображения также могут кадрироваться под требования площадки.
> 
> **Частичная доставка.** У поста есть общий статус и результат по каждой сети. Статус `partial` означает, что часть площадок приняла материалы. Интеграция может получить ссылки на успешные посты и причины остальных ошибок. Повтор всей отправки рискует создать дубликаты. [Справочник публикаций](https://www.oriorai.com/developers/reference/social-posts) описывает статусы и поля результата.
> 
> **Snapchat** упомянут на [странице о сервисе](https://www.oriorai.com/about), в политике конфиденциальности и описании приложения. В текущем руководстве API и на странице MCP его нет. При планировании автоматизации следует рассчитывать на пять сетей из таблицы. Наличие Snapchat в конкретной версии приложения стоит проверить до запуска кампании.
> 
> <a id="community"></a>
> 

<a id="src-2-011"></a>

### SRC-2-011 — 9. Приложение, чат-ассистенты и API

Источник: [2.md L285–L326](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/2.md#L285-L326) · mapped to §51–53,88–90,107,125 · status: historical/reference evidence.

> ## 9. Приложение, чат-ассистенты и API
> 
> | Канал | Подходящая задача | Особенности |
> | --- | --- | --- |
> | Сайт Orior | Собрать персонажа, подобрать постановку и проверить кадр вручную | Визуальная работа с примерами, референсами и библиотекой |
> | Orior Studio для iPhone | Подготовить серию с телефона и спланировать публикации | В описании указаны календарь, шаблоны, работа с товарами и соцсетями |
> | MCP | Дать задание на естественном языке из поддерживаемого ассистента | Использует баланс Orior и цены API. Права и лимиты задаются для каждого подключения |
> | REST API | Связать Orior с каталогом товаров, внутренней системой или собственным приложением | Программное управление объектами, очередью, бюджетом и результатами публикаций |
> 
> ### Что можно поручить ассистенту
> 
> [MCP](https://www.oriorai.com/mcp) — протокол, через который внешнее приложение получает доступ к инструментам Orior. В списке клиентов сервиса есть ChatGPT, Claude, Claude Code и Grok Bot. Для подключения используется адрес `https://www.oriorai.com/api/mcp`. В клиентах с поддержкой входа достаточно авторизоваться в Orior. Доступность пользовательских подключений зависит также от настроек клиента и организации.
> 
> | Разрешение | Доступные действия |
> | --- | --- |
> | Чтение — `read` | Проверить баланс и цены, найти персонажа или товар, посмотреть готовые материалы |
> | Генерация — `generate` | Загружать файлы, создавать и менять персонажей и товары, запускать задачи за кредиты |
> | Публикация — `social` | Подключать социальные аккаунты, размещать материалы и назначать время выхода |
> 
> Так можно разделить согласование бюджета, выбор кадра и разрешение на публикацию.
> 
> > Найди ведущую и белую кружку в моей библиотеке. Рассчитай цену четырёх фотографий 2K и восьмисекундного ролика Veo 3 Fast из выбранного фото. Покажи смету до запуска. После согласования создай только фотографии. Дождись выбора кадра для видео. Ничего не публикуй без отдельного подтверждения.
> 
> Для каждого подключения можно задать месячный предел расходов и отозвать доступ. Если ассистент нужен только для подбора готовых материалов и оценки бюджета, достаточно чтения. Права на генерацию и публикацию включаются отдельно. [Документация MCP](https://www.oriorai.com/developers/mcp) описывает доступные команды и шаблоны заданий.
> 
> ### Как устроена интеграция для разработчиков
> 
> Базовый адрес REST API — `https://www.oriorai.com/api/v1`. Orior публикует [описание API и спецификацию OpenAPI](https://www.oriorai.com/developers). Доступ к API и MCP заявлен на всех тарифах. Применяются ограничения плана и доступного баланса.
> 
> 1. **Проверить условия.** Запросы `GET /account` и `GET /models` возвращают лимиты, баланс и доступные параметры. Для конкретного запроса запрашивают цену через `POST /quote`.
> 2. **Подготовить исходники.** Загрузить медиа и сохранить идентификаторы персонажей и товаров. Повторное использование идентификаторов избавляет от лишней отправки файлов.
> 3. **Запустить задачу.** Вызов `POST /images` или `POST /videos` возвращает HTTP 202 и идентификатор. Задача проходит очередь и обработку. Принятие запроса ещё не означает готовность материала.
> 4. **Получить результат.** Можно опрашивать статус или получать подписанные уведомления о событиях через вебхуки. История обработки показывает, на каком этапе произошёл сбой, была ли повторная попытка и применялась ли резервная модель.
> 5. **Проверить и отправить.** После одобрения материала `POST /social/posts` публикует его или ставит в расписание. Результаты по площадкам сохраняют отдельно.
> 6. **Контролировать расходы.** Для операций записи нужен `Idempotency-Key`. При повторе того же запроса после сетевого сбоя используют прежнее значение, чтобы избежать повторного списания. Для новой задачи нужен новый ключ. Лимит расходов устанавливается на каждый ключ.
> 
> Для командной работы важно, что ключи участников используют баланс владельца команды и лимиты его плана. Наличие тарифа Agency само по себе не подтверждает отдельные клиентские бюджеты, многоступенчатое согласование или специальную роль проверяющего.
> 
> Детали реализации — [жизненный цикл генерации](https://www.oriorai.com/developers/generations), [условия API](https://www.oriorai.com/developers/terms) и [история изменений](https://www.oriorai.com/developers/changelog).
> 
> <a id="rights"></a>
> 

<a id="src-3-008"></a>

### SRC-3-008 — 7. Интеграции и публикация

Источник: [3.md L142–L152](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/3.md#L142-L152) · mapped to §51–53,88–90,107,125 · status: historical/reference evidence.

> ## 7. Интеграции и публикация
> 
> | Направление | Что заявлено | Где проходит граница |
> |---|---|---|
> | Импорт магазина | Подключение магазина и получение каталога. Starter предусматривает один магазин | Не опубликован полный перечень поддерживаемых платформ, лимитов на товары и частоты синхронизации |
> | Nuvemshop | В [условиях](https://snew.ai/terms?lang=en) прямо упомянуто обновление изображений товара | Действие зависит от выданных разрешений. Отключение не отменяет сделанные изменения |
> | Instagram и магазин | На [тарифе Pro](https://snew.ai/pricing?lang=en) заявлена отправка утверждённых материалов в оба канала | Типы публикаций, расписание, география и требования к аккаунту публично не детализированы |
> | Несколько брендов | Pro предусматривает до пяти брендов | Число брендов нельзя автоматически считать числом магазинов, рабочих мест или участников |
> 
> Для команды, работающей через Shopify, WooCommerce или маркетплейс, важно отдельно проверить наличие нужного подключения и возможность записи в карточку. Изготовление изображения под формат площадки полезно и при ручной загрузке.
> 

<a id="src-5-005"></a>

### SRC-5-005 — 4. Интеграции: MCP (AI-агенты) и API

Источник: [5.md L63–L80](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/5.md#L63-L80) · mapped to §51–53,88–90,107,125 · status: historical/reference evidence.

> ## 4. Интеграции: MCP (AI-агенты) и API
> 
> Одной из ключевых технологических особенностей Orior AI является глубокая интеграция с современными AI-агентами через открытый стандарт **Model Context Protocol (MCP)**, а также наличие **API** для разработчиков.
> 
> ### 4.1. Работа через MCP
> * **URL удалённого MCP-сервера:** `https://www.oriorai.com/api/mcp`
> * **Поддерживаемые клиенты:** **Claude**, **ChatGPT**, **Claude Code**, **Grok Bot**.
> * **Процесс работы (Ask → Create → Share):** пользователь описывает задачу обычным языком прямо в чате с AI-агентом (например, *«Сделай 3 UGC-фото моего персонажа для Instagram и запланируй публикацию на завтра в 9:00 с короткой подписью»*). Агент сам вызывает инструменты Orior AI, генерирует контент и публикует его в соцсети.
> 
> ### 4.2. Безопасность и контроль агента
> * **Авторизация без API-ключей:** подключение агентов происходит через стандартный вход в аккаунт Orior AI (при необходимости API-ключ всё равно доступен для кастомных интеграций).
> * **Гранулярные права доступа:** пользователь сам определяет, может ли агент только просматривать аккаунт, тратить кредиты на генерацию или публиковать посты.
> * **Месячные лимиты расходов:** для каждого подключённого приложения можно задать потолок траты кредитов в месяц — при достижении лимита операции останавливаются.
> * **Подтверждение стоимости:** агент может предварительно проверять цену генерации и запрашивать подтверждение пользователя.
> * **Управление подключениями:** все подключённые приложения отображаются в дашборде и могут быть отключены в один клик.
> 
> ---
> 

<a id="src-7-009"></a>

### SRC-7-009 — 8. Интеграции и автоматизация

Источник: [7.md L136–L154](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/7.md#L136-L154) · mapped to §51–53,88–90,107,125 · status: historical/reference evidence.

> ## 8. Интеграции и автоматизация
> 
> ### MCP (Model Context Protocol)
> - Работает с Claude, ChatGPT, Grok Bot, VS Code и любыми MCP-клиентами.
> - Агент может создавать персонажей, генерировать фото/видео и публиковать посты прямо из чата.
> - Не нужен API-ключ (можно логиниться через OAuth).
> - Полный контроль лимитов кредитов и разрешений.
> 
> ### REST API
> - Доступен на всех тарифах.
> - Те же кредиты и лимиты, что и в приложении.
> 
> ### Другие
> - Hermes Agent (Telegram)
> - Claude Code / Codex / T3 Code
> - Прямая публикация в 6 соцсетей
> 
> ---
> 

## Delivery, brand & measurement

<a id="src-1-011"></a>

### SRC-1-011 — 10. Brand Platform

Источник: [1.md L155–L183](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/1.md#L155-L183) · mapped to §11,62,82,119–134 · status: historical/reference evidence.

> ## 10. Brand Platform
> 
> **Характер бренда:** простой, уверенный, современный, технологичный, доброжелательный. Премиальность проявляется в ясности и аккуратности, а не в сложности и дорогих обещаниях.
> 
> **Tone of voice:** говорить на языке предпринимателя. Короткие активные фразы, конкретные действия, минимальная техническая терминология. Узбекская коммуникация — естественная, понятная локальной аудитории; русский — полноценная версия, а не дословный машинный перевод.
> 
> **Ключевое сообщение:** «Ваш товар. Продажи проще.» / «Mahsulot sizdan. Savdo oson.»
> 
> **Рабочие варианты слоганов (не финальное утверждение):**
> 
> | UZ | RU |
> |---|---|
> | Yukla. Ulash. Sot. | Загрузи. Поделись. Продавай. |
> | Mahsulot sizdan. Savdo oson. | Товар ваш. Продавать легко. |
> | Bir rasm — savdoga birinchi qadam. | Одно фото — первый шаг к продаже. |
> 
> **CTA:** «Начать продавать» / «Sotishni boshlash»; «Добавить товар» / «Mahsulot qo‘shish». До фактического запуска — «Попробовать прототип», «Оставить заявку на пилот» / «Sinovga yozilish», если существует действующий механизм приёма заявок.
> 
> ### Design System V1.0
> 
> | Токен | Цвет |
> |---|---|
> | Background | `#F9FAF7` |
> | Primary | `#171A16` |
> | Accent | `#DFF2A5` |
> | Secondary | `#6A7165` |
> 
> Логотип в текущем прототипе: `TEZSOT.` со спокойным зелёным акцентом на точке. Визуальная система — mobile first, натуральные предметные фотографии, крупная типографика, белые карточки, мягкие скругления, минимальный визуальный шум. Motion — короткий и функциональный, с поддержкой reduced motion. Избегать пластиковых AI-визуалов, агрессивного неона и ненужных декоративных эффектов.
> 

<a id="src-1-012"></a>

### SRC-1-012 — 11. Маркетинговая стратегия: Uzbekistan First

Источник: [1.md L184–L216](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/1.md#L184-L216) · mapped to §11,62,82,119–134 · status: historical/reference evidence.

> ## 11. Маркетинговая стратегия: Uzbekistan First
> 
> Сначала доказать полезность для локальных продавцов, затем масштабироваться. Приоритет — проверяемые сценарии и обратная связь, а не охват ради охвата.
> 
> | Канал | Задача | Контент / действие |
> |---|---|---|
> | Instagram Reels | Awareness и демонстрация | Один товар → путь к карточке и продаже; короткие ролики |
> | Telegram | Доверие и активация | Кейсы, обновления продукта, помощь пилотным продавцам |
> | Прямой outreach | Первые интервью и пилоты | Персональное приглашение действующим магазинам |
> | Микроавторы и продавцы | Social proof | Реальная демонстрация продукта после согласия участников |
> | Партнёрский маркетинг | Доступ к аудитории малого бизнеса | Совместные пилоты после согласования |
> | Лендинг | Сбор интереса и активация | Короткое УТП, сценарий, условия, понятный CTA |
> 
> ### Контентные рубрики
> 
> 1. **Problem → Solution:** почему запуск продажи сегодня занимает много действий.
> 2. **Product in Action:** запись реального интерфейса, от фотографии до проверенной карточки.
> 3. **Before / After:** визуальная подготовка одного и того же товара; чётко обозначать демонстрационные материалы.
> 4. **Seller Education:** цена, себестоимость, валовая прибыль, бюджет и контроль расходов.
> 5. **Build in Public:** честное развитие MVP и приглашение к тестированию.
> 6. **Seller Stories:** реальные участники пилота, только с согласия и подтверждёнными результатами.
> 
> ### Гипотезы рекламных сообщений
> 
> | Hook RU | Hook UZ | Что проверяем |
> |---|---|---|
> | Товар есть. С чего начать продажи? | Mahsulot bor. Savdoni nimadan boshlash kerak? | Боль начинающего продавца |
> | Не собирайте продажу из пяти сервисов. | Savdo uchun bir nechta servisda ishlamang. | Ценность единого сценария |
> | Загрузите фото. Подготовьте товар к продаже. | Rasm yuklang. Mahsulotni savdoga tayyorlang. | Простота первого действия |
> | Первый товар — без подписки. | Birinchi mahsulot — obunasiz. | Чувствительность к офферу |
> 
> Перед публикацией проверить формулировки на соответствие текущей доступности продукта. Для раннего прототипа акцент — подготовка товара и приглашение в пилот, а не обещание работающей оплаты и автоматического запуска рекламы.
> 

<a id="src-1-013"></a>

### SRC-1-013 — 12. Воронка и метрики

Источник: [1.md L217–L234](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/1.md#L217-L234) · mapped to §11,62,82,119–134 · status: historical/reference evidence.

> ## 12. Воронка и метрики
> 
> **Воронка:** просмотр контента → переход на страницу → интерес к пилоту / открытие приложения → первый добавленный товар → проверенная карточка → подготовленные материалы → публикация → первая подтверждённая покупка → повторная продажа.
> 
> | Этап | Событие / показатель |
> |---|---|
> | Acquisition | Уникальные переходы, CPL/CAC после определения платного целевого события |
> | Activation | Доля пользователей, добавивших первый валидный товар; время до этого действия |
> | Product readiness | Доля товаров с проверенными названием, ценой и источником |
> | Creative | Доля товаров с утверждённым креативом (после подключения) |
> | Commerce | Доля опубликованных товаров и подтверждённые оплаченные заказы |
> | Retention | Повторное добавление товара, возвращение продавца, активные продавцы |
> | Economics | GMV, комиссионная выручка, подписки, CAC, стоимость AI и поддержки |
> 
> **North Star (целевая):** количество продавцов с хотя бы одной подтверждённой успешной продажей за месяц. До появления checkout и реальных оплат использовать прокси-метрику — количество продавцов с первым подготовленным товаром. Не смешивать эти показатели.
> 
> Результаты пилота, CAC, конверсии, оборот и окупаемость пока не подтверждены. Все количественные маркетинговые цели формировать как гипотезы после первых интервью и тестов.
> 

<a id="src-1-014"></a>

### SRC-1-014 — 13. Текущий статус продукта

Источник: [1.md L235–L254](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/1.md#L235-L254) · mapped to §11,62,82,119–134 · status: historical/reference evidence.

> ## 13. Текущий статус продукта
> 
> На 17 декабря 2026 года:
> 
> | Возможность | Статус |
> |---|---|
> | Intro V5.1 | Технически принят в браузерном CI |
> | Add Product V2.1 | Принят в браузерном CI; фото, ссылка, предпросмотр, валидация, локальный черновик |
> | Product Editor V2.0 | Реализован ручной режим, фото, цена, себестоимость, маржа, наличие и переход к заготовке Creative Studio; полная приёмка V2 ещё открыта |
> | UZ / RU | Реализовано в текущих экранах |
> | AI-генерация фото, текстов, UGC | Не подключена |
> | Автоматический импорт товара по URL | Не подключён; сейчас ссылка проверяется и сохраняется |
> | Creative Studio | Подготовлен переход и передача данных; полноценная генерация не реализована |
> | Meta Ads / Telegram Ads | Не подключены |
> | Checkout / Click / реальные оплаты | Не подключены |
> | Sales Dashboard | Запланирован |
> | Физические смартфоны и камера | Полная приёмка не выполнена |
> 
> Текущая кодовая база: `amediateam/demo` (Next.js, React, TypeScript). Технический CI не является подтверждением готовности к коммерческому запуску или наличия реальных продаж. Публичный деплой в рамках текущей разработки не выполнялся.
> 

<a id="src-1-015"></a>

### SRC-1-015 — 14. Правила коммуникации: что можно и нельзя обещать

Источник: [1.md L255–L262](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/1.md#L255-L262) · mapped to §11,62,82,119–134 · status: historical/reference evidence.

> ## 14. Правила коммуникации: что можно и нельзя обещать
> 
> **Можно сейчас:** рассказывать о концепции TEZSOT, демонстрировать реально работающие экраны, приглашать продавцов к интервью и пилоту при наличии канала записи, объяснять целевой сценарий и условия первого товара как концепцию монетизации.
> 
> **Только после подтверждения:** «AI создаёт рекламу», «запускает рекламу автоматически», «принимает оплату через Click», «официальный партнёр Meta», «продажи за N минут», конкретные тарифы и результаты клиентов.
> 
> **Нельзя обещать:** гарантированные продажи, доход, ROAS, одобрение рекламы, бесплатный рекламный бюджет, отсутствие всех комиссий, несуществующие партнёрства, выдуманные отзывы или оплаченные заказы. Демо-визуалы и сценарии следует маркировать как демонстрационные.
> 

<a id="src-1-016"></a>

### SRC-1-016 — 15. Первые задачи маркетинговой команды

Источник: [1.md L263–L274](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/1.md#L263-L274) · mapped to §11,62,82,119–134 · status: historical/reference evidence.

> ## 15. Первые задачи маркетинговой команды
> 
> - Провести интервью с активными продавцами Instagram/Telegram и проверить проблему, альтернативы, стоимость ручной подготовки товара и готовность платить.
> - Собрать конкурентную карту: link-in-bio commerce, payment links, AI creative, рекламные инструменты и локальные решения. Проверять текущие данные и цены отдельно.
> - Сформировать 2–3 ICP-гипотезы и тестируемые офферы; не утверждать тарифы без согласования с продуктом.
> - Подготовить UZ/RU messaging, визуальную систему, лендинг пилота и сценарии коротких демонстрационных роликов.
> - Запланировать первую группу пилотных продавцов, согласовать способ сбора заявок и обратной связи.
> - Вместе с продуктовой командой определить события аналитики и критерии активации.
> - Согласовать коммуникацию о партнёрствах, комиссиях, рекламных бюджетах и платёжных сценариях до запуска кампаний.
> 
> **Предлагаемый результат первого маркетингового спринта:** подтверждённый проблемный сегмент, первичные интервью, матрица офферов, сценарии контента UZ/RU, измеримая воронка пилота и список вопросов для продуктовой команды. Количественные KPI и бюджет утверждаются отдельно.
> 

<a id="src-1-017"></a>

### SRC-1-017 — 16. Готовые описания для маркетинга

Источник: [1.md L275–L290](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/1.md#L275-L290) · mapped to §11,62,82,119–134 · status: historical/reference evidence.

> ## 16. Готовые описания для маркетинга
> 
> ### Краткое описание (RU)
> 
> TEZSOT — создаваемая AI-платформа для предпринимателей, которая упрощает путь от фотографии товара до онлайн-продажи. Добавьте товар, подготовьте карточку и управляйте следующим шагом из одного интерфейса. Первый товар — без подписки по целевой модели продукта; AI, реклама и оплата развиваются поэтапно.
> 
> ### Qisqa ta’rif (UZ)
> 
> TEZSOT — tadbirkorlar uchun yaratilayotgan AI savdo platformasi. U mahsulot rasmidan onlayn savdogacha bo‘lgan jarayonni soddalashtirishga yordam beradi. Mahsulotni qo‘shing, ma’lumotlarini tayyorlang va keyingi bosqichga o‘ting. Birinchi mahsulot uchun obuna talab qilinmasligi rejalashtirilgan; AI, reklama va to‘lov imkoniyatlari bosqichma-bosqich joriy etiladi.
> 
> ### Целевая формулировка после запуска интеграций (не использовать как обещание текущего MVP)
> 
> TEZSOT помогает продавать товары онлайн: загрузите фото, подготовьте контент с AI, опубликуйте страницу товара, запустите продвижение и принимайте оплату — в одном простом сценарии.
> 
> ---
> 

<a id="src-1-018"></a>

### SRC-1-018 — 17. Что требует утверждения основателем и командой

Источник: [1.md L291–L296](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/1.md#L291-L296) · mapped to §11,62,82,119–134 · status: historical/reference evidence.

> ## 17. Что требует утверждения основателем и командой
> 
> Финальный слоган; юридическое наименование и официальный домен; точная ставка комиссии и тарифы подписки; условия первого товара; объём AI-кредитов; платёжная модель и партнёры; модель рекламного биллинга; сроки коммерческого запуска; реальные KPI пилота; политика обработки данных и пользовательские условия. До утверждения эти пункты не должны превращаться в публичные обещания.
> 
> **Рабочий принцип TEZSOT:** не заставлять пользователя разбираться в инструментах. Показывать пользу, выделять главное, быстро проверять гипотезы и улучшать продукт по реальным данным.
> 

<a id="src-5-007"></a>

### SRC-5-007 — 6. Технологии, экосистема и безопасность

Источник: [5.md L102–L109](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/5.md#L102-L109) · mapped to §11,62,82,119–134 · status: historical/reference evidence.

> ## 6. Технологии, экосистема и безопасность
> 
> * **Генеративный пайплайн:** используются современные генеративные модели, дообученные (fine-tuned) под задачи фотореализма, структурного контроля позы и жёсткого сохранения идентичности персонажа без «дрейфа» черт лица.
> * **Экосистема:** помимо веб-платформы, у проекта есть мобильное приложение для iOS — **Orior Studio: AI Photo & Video**.
> * **Trust & Safety:** в платформу встроены механизмы безопасности и модерации для предотвращения злоупотреблений. Обработка данных ведётся в соответствии с требованиями **GDPR** и международными стандартами конфиденциальности.
> 
> ---
> 

<a id="src-7-006"></a>

### SRC-7-006 — 5. Технология

Источник: [7.md L76–L87](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/7.md#L76-L87) · mapped to §11,62,82,119–134 · status: historical/reference evidence.

> ## 5. Технология
> 
> - State-of-the-art generative AI models, fine-tuned специально под:
>   - Фотореализм
>   - Identity consistency (без character drift)
>   - Structural / pose control
> - Результат должен быть неотличим от реальной фотографии.
> - Нет «пластикового AI-look».
> - Multi-engine подход для видео (7 провайдеров).
> 
> ---
> 

## Safety, privacy & technical constraints

<a id="src-2-012"></a>

### SRC-2-012 — 10. Права, ограничения и данные

Источник: [2.md L327–L359](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/2.md#L327-L359) · mapped to §78,93–95,109 · status: historical/reference evidence.

> ## 10. Права, ограничения и данные
> 
> ### Права на материалы
> 
> По [условиям использования](https://www.oriorai.com/terms), автор сохраняет права на переданные запросы и исходные изображения. Orior получает разрешение использовать их для оказания услуги. При соблюдении условий и своего тарифного плана пользователь получает права на созданные изображения. Условия допускают личное и коммерческое использование сгенерированного контента.
> 
> Формулировка о принадлежности прав прямо упоминает изображения. Для передачи клиенту исключительных прав на видео, голос или готовый клип из UGC Kit стоит отдельно проверить объём лицензии. Для набора реакций прямо указано использование в постах и рекламе собственных и клиентских приложений. Эксклюзивность конкретного лица или клипа из набора не обещана.
> 
> ### Ограничения на создание и публикацию
> 
> - Для изображения реального человека нужно разрешение. [Условия API](https://www.oriorai.com/developers/terms) отдельно требуют документированного согласия. Для чужих фото, музыки, видео и графики нужны права на соответствующее использование.
> - Запрещены вводящие в заблуждение подделки, выдача себя за другого человека, нарушение интеллектуальных прав, противоправные материалы, травля, разжигание ненависти и сексуально откровенный контент.
> - При публикации через API нужно иметь полномочия управлять аккаунтом, соблюдать правила площадки и сохранять обязательную маркировку происхождения материалов. Рекламную сцену с вымышленным героем нельзя представлять как подтверждённый отзыв реального клиента.
> - На сайте описана дополнительная модель изображений **Flexible** для некоторых модных образов. Она доступна только в веб-версии и требует принятия отдельных правил. Допускаются только совершеннолетние участники с их разрешения. Запрещены образы публичных лиц, несовершеннолетних, нагота и сексуальный контент. Результаты нельзя размещать в Community или публиковать как шаблоны.
> - В политике конфиденциальности Orior указано, что сервис не предназначен для лиц младше 18 лет. Возрастной рейтинг магазина приложений следует отличать от этого условия.
> 
> ### Какие данные обрабатываются и когда их удаляют
> 
> Orior описывает анализ геометрии лица для создания модели персонажа как обработку биометрических данных. Для выполнения запросов сервис передаёт материалы сторонним поставщикам ИИ. Политика называет среди них Google Gemini, KIE, Kling, Seedance и Veo. По заявлению Orior, пользовательский контент не используется для обучения моделей. Это описание политики поставщика, независимый аудит не проводился.
> 
> | Данные | Заявленный срок или условие удаления |
> | --- | --- |
> | Временные входные файлы API | Через 7 дней, кроме файлов, прикреплённых к персонажу или товару |
> | Модель лица | При удалении персонажа или закрытии аккаунта |
> | Результаты генераций API | До удаления соответствующего материала или аккаунта |
> | Токен социальной сети | При отключении социальной учётной записи |
> | Данные аккаунта | В течение 30 дней после удаления аккаунта |
> | Платёжные записи | 7 лет |
> 
> Для проекта с реальным лицом полезно заранее согласовать срок использования образа, допустимые товары, список площадок и порядок удаления. В конце проекта отдельно проверить профиль, библиотеку, выгрузки и опубликованные посты. Основание — [политика конфиденциальности](https://www.oriorai.com/privacy) и [раздел 7 условий API](https://www.oriorai.com/developers/terms). Для обращений по данным Orior указывает [support@oriorai.com](mailto:support@oriorai.com).
> 
> <a id="evaluation"></a>
> 

<a id="src-3-010"></a>

### SRC-3-010 — 9. Права на материалы и данные магазина

Источник: [3.md L180–L190](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/3.md#L180-L190) · mapped to §78,93–95,109 · status: historical/reference evidence.

> ## 9. Права на материалы и данные магазина
> 
> Оператором Snew указан **Superskills LLC, США**. На дату обзора [условия использования](https://snew.ai/terms?lang=en) и [политика конфиденциальности](https://snew.ai/privacy?lang=en) помечены как проекты от 9 сентября 2026 года (*Draft for review*). Ниже изложены опубликованные положения. Для договора с брендом или агентством важна редакция, фактически принятая при оформлении.
> 
> - **Исходники.** Пользователь сохраняет имеющиеся права на фотографии, марки и тексты. Он отвечает за разрешения на их использование, включая изображения узнаваемых людей. Для фото детей отдельно упоминается разрешение законного представителя.
> - **Коммерческое использование.** В FAQ Snew заявляет коммерческое использование результатов с товарами пользователя на платных планах. Условия учитывают права на исходники и правила поставщиков ИИ. Сервис не гарантирует исключительность результата, его охраноспособность, точность деталей или рост продаж.
> - **Обработка данных.** Сервис может обрабатывать фото, видео, текстовые инструкции, сценарии, сообщения, сведения о бренде, состояние досок и данные подключённого каталога. Для выполнения запроса часть контента может передаваться внешним поставщикам.
> - **Поставщики.** В политике упомянуты Supabase и Vercel для инфраструктуры, Stripe для платежей, OpenAI и fal для ИИ-операций. Набор зависит от запроса. В проекте нет безусловной гарантии отсутствия хранения или использования данных для обучения.
> - **Хранение.** Срок до 90 дней указан для событий воронки авторизованных пользователей. Распространять его на фотографии, каталоги и все результаты генерации нельзя. Удаление доски, отключение магазина и закрытие аккаунта имеют разные последствия. Импортированные копии и уже опубликованные файлы могут сохраниться.
> - **Поддержка.** По вопросам доступа, экспорта, удаления данных и закрытия аккаунта Snew указывает [contact@snew.ai](mailto:contact@snew.ai). Для значимых кампаний стоит хранить собственные копии исходников и финальных файлов.
> 

<a id="src-4-008"></a>

### SRC-4-008 — Права собственности и коммерческое использование

Источник: [4.md L76–L81](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/4.md#L76-L81) · mapped to §78,93–95,109 · status: historical/reference evidence.

> ## Права собственности и коммерческое использование
> 
> Вы сохраняете права на созданные изображения и контент. Платные тарифы включают коммерческое использование всего, что сгенерировано с вашими товарами.
> 
> Вы должны иметь необходимые права на загружаемые фото, бренды и изображения идентифицируемых людей (включая ограничения на детей).
> 

<a id="src-6-008"></a>

### SRC-6-008 — 7. Бизнес-модель, права и условия использования

Источник: [6.md L83–L90](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/6.md#L83-L90) · mapped to §78,93–95,109 · status: historical/reference evidence.

> ## 7. Бизнес-модель, права и условия использования
> 
> * **Модель оплаты:** Подписка с помесячной оплатой или годовой тариф (предоставляется скидка в размере 2 бесплатных месяцев).
> * **Управление подпиской:** Полная гибкость — отменить подписку можно в любой момент в настройках аккаунта без звонков менеджеру и заполнения сложных форм.
> * **Права собственности (IP):** Все сгенерированные изображения и видео принадлежат пользователю. Платные тарифы включают полные права на коммерческое использование контента, созданного на основе товаров бренда.
> 
> ---
> 

## Evidence, quality & evaluation

<a id="src-2-014"></a>

### SRC-2-014 — 12. Источники и границы проверки

Источник: [2.md L381–L394](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/2.md#L381-L394) · mapped to §77,119,128–132 · status: historical/reference evidence.

> ## 12. Источники и границы проверки
> 
> | Что проверялось | Основные источники |
> | --- | --- |
> | Позиционирование, примеры и публичный интерфейс | [Главная страница](https://www.oriorai.com/), [About](https://www.oriorai.com/about), [Community](https://www.oriorai.com/gallery), [UGC Kit](https://www.oriorai.com/ugc) |
> | Способы создания материалов | [Первый персонаж](https://www.oriorai.com/blog/free-ai-character-generator), [перенос позы](https://www.oriorai.com/blog/copy-any-pose-onto-your-ai-character), [персонажи и товары](https://www.oriorai.com/developers/guides/characters), [модели](https://www.oriorai.com/developers/models) |
> | Подписки и стоимость операций | [Веб-тарифы](https://www.oriorai.com/pricing), [списание кредитов](https://www.oriorai.com/developers/pricing), [лимиты](https://www.oriorai.com/developers/limits) |
> | Каналы доступа и распространения | [Приложение для iPhone](https://apps.apple.com/us/app/orior-studio-ai-photo-video/id6760935946), [MCP](https://www.oriorai.com/mcp), [API](https://www.oriorai.com/developers), [социальные сети](https://www.oriorai.com/developers/social) |
> | Правила и данные | [Terms of Use](https://www.oriorai.com/terms), [API Terms](https://www.oriorai.com/developers/terms), [Privacy Policy](https://www.oriorai.com/privacy), [Community Guidelines](https://www.oriorai.com/community-guidelines) |
> 
> При расхождениях для веб-подписки использованы цены из интерактивной формы сайта, для интеграций — профильная документация API, для iPhone — описание приложения разработчиком. Цены, перечень моделей, условия акций и поддержка площадок могут измениться.
> 
> Открытые источники не позволяют установить фактическую долю удачных генераций, стабильность доставки, качество конкретного языка и влияние на продажи. Описанные сценарии и критерии пилота позволяют проверить эти показатели на собственных материалах.
> 

<a id="src-3-012"></a>

### SRC-3-012 — Источники и границы проверки

Источник: [3.md L206–L217](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/3.md#L206-L217) · mapped to §77,119,128–132 · status: historical/reference evidence.

> ## Источники и границы проверки
> 
> Все ссылки ведут на официальные страницы Snew. Дата проверки — **21 декабря 2026 года**.
> 
> | Источник | Что по нему проверялось |
> |---|---|
> | [Главная и интерактивное демо](https://snew.ai/) · [О сервисе](https://snew.ai/about?lang=en) | Позиционирование, роль агента, постановка кадра, работа с черновиками |
> | [Библиотека](https://snew.ai/library?lang=en) · [Фильтр Fragrance](https://snew.ai/library?lang=en&seg=fra) | Примеры пресетов и видимые параметры формы до загрузки фотографии |
> | [Категории](https://snew.ai/categories?lang=en) · [Кампании по категориям](https://snew.ai/for?lang=en) | Ассортимент, сценарии и рекомендации по проверке. Прямые ссылки на страницы товаров приведены в разделе 5 |
> | [Регистрация](https://snew.ai/signup?lang=en) · [Тарифы и FAQ](https://snew.ai/pricing?lang=en) | Вход, цены при переключении периода оплаты, лимиты и заявленные права |
> | [Условия использования](https://snew.ai/terms?lang=en) · [Политика конфиденциальности](https://snew.ai/privacy?lang=en) | Подключения, публикация, кредиты, обработка данных и оговорки о результатах |
> 

<a id="src-4-012"></a>

### SRC-4-012 — Краткое резюме

Источник: [4.md L108–L117](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/4.md#L108-L117) · mapped to §77,119,128–132 · status: historical/reference evidence.

> ## Краткое резюме
> 
> Snew работает как автономная креативная команда для e-commerce брендов. Он убирает традиционные барьеры студийного продакшена и промпт-инжиниринга, выдавая профессионально направленные, on-brand кампанийные ассеты из фото товаров, которые у вас уже есть. Агенты изучают бренд и контекст, рекомендуют или инициируют работу и позволяют быстро публиковать, сохраняя контроль.
> 
> Идеально подходит командам, которым нужно больше качественных визуалов, чем позволяет традиционный продакшен.
> 
> ---
> 
> *Источники: официальный сайт (snew.ai), страница About, лендинг, страницы категорий, Terms of Use, профили компании и публичные заявления основателя (по состоянию на декабрь 2026). Продукт активно развивается.*
> 

<a id="src-6-009"></a>

### SRC-6-009 — 8. Конкурентные преимущества

Источник: [6.md L91–L95](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/6.md#L91-L95) · mapped to §77,119,128–132 · status: historical/reference evidence.

> ## 8. Конкурентные преимущества
> 
> 1. **Фокус исключительно на e-commerce:** В отличие от универсальных ИИ-генераторов, Snew заточен под задачи продаж, сохраняя узнаваемость товара, корректный масштаб и физику материалов.
> 2. **Нулевой порог входа (No-Prompt):** Убирает необходимость изучать промпт-инжиниринг — интерфейс работает в парадигме арт-дирекшена и выбора стилей.
> 3. **Сквозной цикл (End-to-End):** Объединяет в одном окне импорт каталога, генерацию фото/видео, обучение на ДНК бренда и публикацию в магазин.

<a id="src-7-011"></a>

### SRC-7-011 — 10. Ключевые преимущества (Value Proposition)

Источник: [7.md L167–L180](https://github.com/bozorkom21/tezsot/blob/main/docs/unsort/7.md#L167-L180) · mapped to §77,119,128–132 · status: historical/reference evidence.

> ## 10. Ключевые преимущества (Value Proposition)
> 
> 1. **Идеальная консистентность персонажа** — главное конкурентное преимущество.
> 2. Полный пайплайн в одном месте: создание → генерация → публикация.
> 3. Multi-engine видео (7 моделей).
> 4. Доступная цена входа (€15/мес) по сравнению с традиционным UGC.
> 5. Мощная автоматизация через AI-агентов (MCP).
> 6. Бесплатный старт (первый персонаж + Free-аккаунт).
> 
> ---
> 
> **Дата составления описания:** 21 декабря 2026  
> **Источники:** официальный сайт oriorai.com (главная, About, Pricing, FAQ, MCP, UGC, блог), TrustMRR и публичные материалы.
> 

<a id="appendix-b"></a>

# Appendix B — Source Traceability Matrix & Verification

## B.1 Canonical requirement index

Baseline IDs retained. For decision-derived FR-501–515 and TOOL-001–078 mappings and acceptance, see current F.2–F.4; newer decisions take precedence.

| Requirement ID | Source | Source section / decision | Section about.md | Status |
| --- | --- | --- | --- | --- |
| FR-001 | 1 §7; 3 §§2–6; 4,6; ADR-004 | см. source block matrix | 39,43 | Preserved / CONFIRMED |
| FR-002 | 2 §4; 3 §§3–4; ADR-004 | см. source block matrix | 38–39,49 | Preserved / CONFIRMED |
| FR-003 | 2 §5; 5 §3; 7 §3; 3 §4; ADR-004 | см. source block matrix | 40 | Preserved / CONFIRMED |
| FR-004 | 2 §§1–7,10; 5 §7; 7; ADR-004 | см. source block matrix | 35,42 | Preserved / CONFIRMED |
| FR-005 | 2 §§3–5,10–11; 5,7; ADR-004 | см. source block matrix | 42 | Preserved / CONFIRMED |
| FR-006 | 1 §§11,14; 2 §§2,6; 3 §4; ADR-006; ADR-004 | см. source block matrix | 38 | Preserved / CONFIRMED |
| FR-007 | 2 §§5,10–11; 5,7; ADR-005; ADR-004 | см. source block matrix | 41 | Preserved / CONFIRMED |
| FR-008 | 3 §§3,7; 4,6; ADR-003; ADR-004 | см. source block matrix | 33,47 | Preserved / CONFIRMED |
| FR-009 | 2 §§3,9–10; 3 §§3,9; ADR-004 | см. source block matrix | 48,50,60 | Preserved / CONFIRMED |
| FR-010 | 3 §§2–6; 4,6; 2 §7; ADR-004 | см. source block matrix | 45 | Preserved / CONFIRMED |
| FR-011 | 2 §6; 3 §3; ADR-006; ADR-004 | см. source block matrix | 46,59 | Preserved / CONFIRMED |
| FR-012 | 2 §§6,8–10; 3 §7; ADR-006; ADR-004 | см. source block matrix | 51–52 | Preserved / CONFIRMED |
| FR-013 | 3 §3; 4,6; 2 §9; ADR-006; ADR-004 | см. source block matrix | 36–37,70 | Preserved / CONFIRMED |
| FR-014 | 1 §§7–9,14; ADR-007; ADR-004 | см. source block matrix | 44,52 | Preserved / CONFIRMED |
| FR-015 | 1 §§6–9,13; ADR-007; ADR-004 | см. source block matrix | 33,43,116 | Preserved / CONFIRMED |
| FR-016 | 1 §12; 2 §11; 3 §10; ADR-006/007; ADR-004 | см. source block matrix | 53,118–119 | Preserved / CONFIRMED |
| FR-101 | Founder decision ADR-005 | Approved option: AI Character Library | 35, 41–42 | Preserved / CONFIRMED |
| FR-102 | Founder decision ADR-005 | Approved option: Custom AI Character | 35, 41–42 | Preserved / CONFIRMED |
| FR-103 | Founder decision ADR-005 | Approved option: Photo to Avatar | 35, 41–42 | Preserved / CONFIRMED |
| FR-104 | Founder decision ADR-005 | Approved option: Digital Twin | 35, 41–42 | Preserved / CONFIRMED |
| FR-105 | Founder decision ADR-005 | Approved option: Character Consistency | 35, 41–42 | Preserved / CONFIRMED |
| FR-106 | Founder decision ADR-005 | Approved option: Persistent AI Voice | 35, 41–42 | Preserved / CONFIRMED |
| FR-107 | Founder decision ADR-005 | Approved option: Voice Cloning | 35, 41–42 | Preserved / CONFIRMED |
| FR-108 | Founder decision ADR-005 | Approved option: Talking Head | 35, 41–42 | Preserved / CONFIRMED |
| FR-109 | Founder decision ADR-005 | Approved option: Product Interaction | 35, 41–42 | Preserved / CONFIRMED |
| FR-110 | Founder decision ADR-005 | Approved option: Lifestyle & Cinematic UGC | 35, 41–42 | Preserved / CONFIRMED |
| FR-111 | Founder decision ADR-005 | Approved option: Multi-Character Scenes | 35, 41–42 | Preserved / CONFIRMED |
| FR-112 | Founder decision ADR-005 | Approved option: Character Storytelling | 35, 41–42 | Preserved / CONFIRMED |
| FR-113 | Founder decision ADR-005 | Approved option: Regional Character Adaptation | 35, 41–42 | Preserved / CONFIRMED |
| FR-114 | Founder decision ADR-005 | Approved option: Brand Ambassador | 35, 41–42 | Preserved / CONFIRMED |
| FR-201 | Founder decision ADR-006 | Approved option: AI Content Strategy | 36–37, 43–53 | Preserved / CONFIRMED |
| FR-202 | Founder decision ADR-006 | Approved option: AI Content Ideas | 36–37, 43–53 | Preserved / CONFIRMED |
| FR-203 | Founder decision ADR-006 | Approved option: Smart Content Calendar | 36–37, 43–53 | Preserved / CONFIRMED |
| FR-204 | Founder decision ADR-006 | Approved option: Cross-Platform Adaptation | 36–37, 43–53 | Preserved / CONFIRMED |
| FR-205 | Founder decision ADR-006 | Approved option: AI Copywriting | 36–37, 43–53 | Preserved / CONFIRMED |
| FR-206 | Founder decision ADR-006 | Approved option: AI Localization | 36–37, 43–53 | Preserved / CONFIRMED |
| FR-207 | Founder decision ADR-006 | Approved option: Social Accounts | 36–37, 43–53 | Preserved / CONFIRMED |
| FR-208 | Founder decision ADR-006 | Approved option: Direct Publishing | 36–37, 43–53 | Preserved / CONFIRMED |
| FR-209 | Founder decision ADR-006 | Approved option: Scheduled Publishing | 36–37, 43–53 | Preserved / CONFIRMED |
| FR-210 | Founder decision ADR-006 | Approved option: Content Approval Workflow | 36–37, 43–53 | Preserved / CONFIRMED |
| FR-211 | Founder decision ADR-006 | Approved option: AI Campaign Builder | 36–37, 43–53 | Preserved / CONFIRMED |
| FR-212 | Founder decision ADR-006 | Approved option: AI Autopilot | 36–37, 43–53 | Preserved / CONFIRMED |
| FR-213 | Founder decision ADR-006 | Approved option: Social Media Analytics | 36–37, 43–53 | Preserved / CONFIRMED |
| FR-214 | Founder decision ADR-006 | Approved option: AI Content Optimization | 36–37, 43–53 | Preserved / CONFIRMED |
| FR-215 | Founder decision ADR-006 | Approved option: Creative A/B Testing | 36–37, 43–53 | Preserved / CONFIRMED |
| FR-216 | Founder decision ADR-006 | Approved option: AI Performance Reports | 36–37, 43–53 | Preserved / CONFIRMED |
| FR-301 | Founder decision ADR-007 | Approved option: Product & Service Catalog | 33, 43–44, 51–53, 116 | Preserved / CONFIRMED |
| FR-302 | Founder decision ADR-007 | Approved option: Smart Product Import | 33, 43–44, 51–53, 116 | Preserved / CONFIRMED |
| FR-303 | Founder decision ADR-007 | Approved option: AI Product Editor | 33, 43–44, 51–53, 116 | Preserved / CONFIRMED |
| FR-304 | Founder decision ADR-007 | Approved option: AI Landing Page Builder | 33, 43–44, 51–53, 116 | Preserved / CONFIRMED |
| FR-305 | Founder decision ADR-007 | Approved option: Business Storefront | 33, 43–44, 51–53, 116 | Preserved / CONFIRMED |
| FR-306 | Founder decision ADR-007 | Approved option: Smart Checkout | 33, 43–44, 51–53, 116 | Preserved / CONFIRMED |
| FR-307 | Founder decision ADR-007 | Approved option: Payment Integration | 33, 43–44, 51–53, 116 | Preserved / CONFIRMED |
| FR-308 | Founder decision ADR-007 | Approved option: Order Management | 33, 43–44, 51–53, 116 | Preserved / CONFIRMED |
| FR-309 | Founder decision ADR-007 | Approved option: Lead Management | 33, 43–44, 51–53, 116 | Preserved / CONFIRMED |
| FR-310 | Founder decision ADR-007 | Approved option: AI Ads Campaign Builder | 33, 43–44, 51–53, 116 | Preserved / CONFIRMED |
| FR-311 | Founder decision ADR-007 | Approved option: Meta Ads Integration | 33, 43–44, 51–53, 116 | Preserved / CONFIRMED |
| FR-312 | Founder decision ADR-007 | Approved option: Multi-Platform Advertising | 33, 43–44, 51–53, 116 | Preserved / CONFIRMED |
| FR-313 | Founder decision ADR-007 | Approved option: Advertising Budget Control | 33, 43–44, 51–53, 116 | Preserved / CONFIRMED |
| FR-314 | Founder decision ADR-007 | Approved option: Conversion Tracking | 33, 43–44, 51–53, 116 | Preserved / CONFIRMED |
| FR-315 | Founder decision ADR-007 | Approved option: AI Ads Optimization | 33, 43–44, 51–53, 116 | Preserved / CONFIRMED |
| FR-316 | Founder decision ADR-007 | Approved option: Sales Dashboard | 33, 43–44, 51–53, 116 | Preserved / CONFIRMED |
| FR-317 | Founder decision ADR-007 | Approved option: Content-to-Sale Attribution | 33, 43–44, 51–53, 116 | Preserved / CONFIRMED |
| FR-318 | Founder decision ADR-007 | Approved option: Service Booking | 33, 43–44, 51–53, 116 | Preserved / CONFIRMED |
| PRD-001 | task.md; ADR-001 | see source block matrix | 3,10 | Preserved / see status in section |
| PRD-002 | task.md; 1–7.md | see source block matrix | 5 | Preserved / see status in section |
| PRD-003 | task.md; 1.md | see source block matrix | 14 | Preserved / see status in section |
| PRD-004 | ADR-003 | see source block matrix | 25 | Preserved / see status in section |
| UX-001 | ADR-003 | see source block matrix | 55 | Preserved / see status in section |
| UX-002 | task.md; 1.md; 2.md | see source block matrix | 66 | Preserved / see status in section |
| AI-001 | 2.md §5; ADR-009 | see source block matrix | 69 | Preserved / see status in section |
| AI-002 | 2.md §9 | see source block matrix | 70 | Preserved / see status in section |
| AI-003 | 2.md §§4,8,9 | see source block matrix | 76 | Preserved / see status in section |
| AI-004 | 2.md §11; 3.md §10 | see source block matrix | 77 | Preserved / see status in section |
| SEC-001 | ADR-006/007; 2.md §9 | see source block matrix | 30 | Preserved / see status in section |
| SEC-002 | task.md | see source block matrix | 56 | Preserved / see status in section |
| SEC-003 | ADR-005; 2.md §10; 3.md §9 | see source block matrix | 78 | Preserved / see status in section |
| DATA-001 | task.md; 2.md §3 | see source block matrix | 86 | Preserved / see status in section |
| INT-001 | 2.md §9; task.md | see source block matrix | 88 | Preserved / see status in section |
| I18N-001 | task.md; ADR-010 | see source block matrix | 100 | Preserved / see status in section |
| I18N-002 | task.md | see source block matrix | 101 | Preserved / see status in section |
| I18N-003 | 2.md §6; task.md | see source block matrix | 106 | Preserved / see status in section |
| BR-001 | 1.md §8; ADR-008 | see source block matrix | 112 | Preserved / see status in section |
| NFR-001 | 1.md §10; task.md | see source block matrix | 65 | Preserved / see status in section |
| NFR-002 | task.md; 2.md §8 | see source block matrix | 97 | Preserved / see status in section |
| NFR-003 | ADR-009; task.md | see source block matrix | 98 | Preserved / see status in section |
| NFR-004 | task.md; 2.md §9 | see source block matrix | 99 | Preserved / see status in section |

## B.2 Source block matrix (all seven files)

| Evidence ID | File | Original lines / heading | Destination section | Status |
| --- | --- | --- | --- | --- |
| [SRC-1-001](#src-1-001) | 1.md | 1–12 · TEZSOT — About the Product | 01–13 | Preserved as evidence; normalized in canonical sections |
| [SRC-1-002](#src-1-002) | 1.md | 13–26 · 01. Product DNA — что такое TEZSOT | 25–53,54–60,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-1-003](#src-1-003) | 1.md | 27–42 · 02. Проблема рынка | 03–24,43 | Preserved as evidence; normalized in canonical sections |
| [SRC-1-004](#src-1-004) | 1.md | 43–58 · 03. Целевая аудитория (ICP) | 03–24,43 | Preserved as evidence; normalized in canonical sections |
| [SRC-1-005](#src-1-005) | 1.md | 59–72 · 04. Jobs To Be Done | 03–24,43 | Preserved as evidence; normalized in canonical sections |
| [SRC-1-006](#src-1-006) | 1.md | 73–90 · 05. Позиционирование и ценностное предложение | 23–24,79–80,111–115 | Preserved as evidence; normalized in canonical sections |
| [SRC-1-007](#src-1-007) | 1.md | 91–106 · 06. Product Journey — от первого знакомства до продажи | 25–53,54–60,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-1-008](#src-1-008) | 1.md | 107–128 · 07. Product Modules — что планируется | 03–24 | Preserved as evidence; normalized in canonical sections |
| [SRC-1-009](#src-1-009) | 1.md | 129–143 · 08. Бизнес-модель | 23–24,79–80,111–115 | Preserved as evidence; normalized in canonical sections |
| [SRC-1-010](#src-1-010) | 1.md | 144–154 · 09. Партнёрская стратегия | 51–53,88–90,107,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-1-011](#src-1-011) | 1.md | 155–183 · 10. Brand Platform | 11,62,82,119–134 | Preserved as evidence; normalized in canonical sections |
| [SRC-1-012](#src-1-012) | 1.md | 184–216 · 11. Маркетинговая стратегия: Uzbekistan First | 11,62,82,119–134 | Preserved as evidence; normalized in canonical sections |
| [SRC-1-013](#src-1-013) | 1.md | 217–234 · 12. Воронка и метрики | 11,62,82,119–134 | Preserved as evidence; normalized in canonical sections |
| [SRC-1-014](#src-1-014) | 1.md | 235–254 · 13. Текущий статус продукта | 11,62,82,119–134 | Preserved as evidence; normalized in canonical sections |
| [SRC-1-015](#src-1-015) | 1.md | 255–262 · 14. Правила коммуникации: что можно и нельзя обещать | 11,62,82,119–134 | Preserved as evidence; normalized in canonical sections |
| [SRC-1-016](#src-1-016) | 1.md | 263–274 · 15. Первые задачи маркетинговой команды | 11,62,82,119–134 | Preserved as evidence; normalized in canonical sections |
| [SRC-1-017](#src-1-017) | 1.md | 275–290 · 16. Готовые описания для маркетинга | 11,62,82,119–134 | Preserved as evidence; normalized in canonical sections |
| [SRC-1-018](#src-1-018) | 1.md | 291–296 · 17. Что требует утверждения основателем и командой | 11,62,82,119–134 | Preserved as evidence; normalized in canonical sections |
| [SRC-2-001](#src-2-001) | 2.md | 1–12 · Orior AI — студия контента с постоянными ИИ-персонажами | 01–13 | Preserved as evidence; normalized in canonical sections |
| [SRC-2-002](#src-2-002) | 2.md | 13–29 · Содержание | 03–24 | Preserved as evidence; normalized in canonical sections |
| [SRC-2-003](#src-2-003) | 2.md | 30–45 · 1. Аудитория и задачи | 03–24,43 | Preserved as evidence; normalized in canonical sections |
| [SRC-2-004](#src-2-004) | 2.md | 46–72 · 2. Путь от идеи до публикации | 51–53,88–90,107,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-2-005](#src-2-005) | 2.md | 73–106 · 3. Персонажи, товары и библиотека | 34–50,68–80,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-2-006](#src-2-006) | 2.md | 107–131 · 4. Создание и редактирование изображений | 34–50,68–80,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-2-007](#src-2-007) | 2.md | 132–171 · 5. Видео, движение и речь | 34–50,68–80,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-2-008](#src-2-008) | 2.md | 172–201 · 6. Планирование и социальные сети | 51–53,88–90,107,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-2-009](#src-2-009) | 2.md | 202–217 · 7. Сообщество, шаблоны и UGC Kit | 34–50,68–80,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-2-010](#src-2-010) | 2.md | 218–284 · 8. Тарифы, кредиты и бюджет | 23–24,79–80,111–115 | Preserved as evidence; normalized in canonical sections |
| [SRC-2-011](#src-2-011) | 2.md | 285–326 · 9. Приложение, чат-ассистенты и API | 51–53,88–90,107,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-2-012](#src-2-012) | 2.md | 327–359 · 10. Права, ограничения и данные | 78,93–95,109 | Preserved as evidence; normalized in canonical sections |
| [SRC-2-013](#src-2-013) | 2.md | 360–380 · 11. Как оценить пригодность для проекта | 23–24,79–80,111–115 | Preserved as evidence; normalized in canonical sections |
| [SRC-2-014](#src-2-014) | 2.md | 381–394 · 12. Источники и границы проверки | 77,119,128–132 | Preserved as evidence; normalized in canonical sections |
| [SRC-3-001](#src-3-001) | 3.md | 1–11 · Snew — создание рекламных материалов для интернет-магазинов | 01–13 | Preserved as evidence; normalized in canonical sections |
| [SRC-3-002](#src-3-002) | 3.md | 12–27 · 1. Задача продукта и аудитория | 25–53,54–60,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-3-003](#src-3-003) | 3.md | 28–50 · 2. Как устроена работа | 03–24 | Preserved as evidence; normalized in canonical sections |
| [SRC-3-004](#src-3-004) | 3.md | 51–78 · 3. Что именно автоматизирует Snew | 03–24 | Preserved as evidence; normalized in canonical sections |
| [SRC-3-005](#src-3-005) | 3.md | 79–102 · 4. Материалы и форматы | 34–50,68–80,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-3-006](#src-3-006) | 3.md | 103–125 · 5. Товарные категории и проверка точности | 03–24,43 | Preserved as evidence; normalized in canonical sections |
| [SRC-3-007](#src-3-007) | 3.md | 126–141 · 6. Три примера использования | 03–24 | Preserved as evidence; normalized in canonical sections |
| [SRC-3-008](#src-3-008) | 3.md | 142–152 · 7. Интеграции и публикация | 51–53,88–90,107,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-3-009](#src-3-009) | 3.md | 153–179 · 8. Подписка и расход кредитов | 23–24,79–80,111–115 | Preserved as evidence; normalized in canonical sections |
| [SRC-3-010](#src-3-010) | 3.md | 180–190 · 9. Права на материалы и данные магазина | 78,93–95,109 | Preserved as evidence; normalized in canonical sections |
| [SRC-3-011](#src-3-011) | 3.md | 191–205 · 10. Как оценить пригодность для магазина | 23–24,79–80,111–115 | Preserved as evidence; normalized in canonical sections |
| [SRC-3-012](#src-3-012) | 3.md | 206–217 · Источники и границы проверки | 77,119,128–132 | Preserved as evidence; normalized in canonical sections |
| [SRC-4-001](#src-4-001) | 4.md | 1–9 · Snew — Автономная креативная команда для e-commerce | 01–13 | Preserved as evidence; normalized in canonical sections |
| [SRC-4-002](#src-4-002) | 4.md | 10–21 · Основное ценностное предложение | 23–24,79–80,111–115 | Preserved as evidence; normalized in canonical sections |
| [SRC-4-003](#src-4-003) | 4.md | 22–31 · Как это работает | 25–53,54–60,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-4-004](#src-4-004) | 4.md | 32–42 · Ключевые возможности | 25–53,54–60,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-4-005](#src-4-005) | 4.md | 43–48 · Изучение бренда и консистентность | 34–50,68–80,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-4-006](#src-4-006) | 4.md | 49–67 · Категории и сценарии использования | 23–24,79–80,111–115 | Preserved as evidence; normalized in canonical sections |
| [SRC-4-007](#src-4-007) | 4.md | 68–75 · Целевая аудитория | 03–24,43 | Preserved as evidence; normalized in canonical sections |
| [SRC-4-008](#src-4-008) | 4.md | 76–81 · Права собственности и коммерческое использование | 78,93–95,109 | Preserved as evidence; normalized in canonical sections |
| [SRC-4-009](#src-4-009) | 4.md | 82–90 · Ценообразование и планы | 23–24,79–80,111–115 | Preserved as evidence; normalized in canonical sections |
| [SRC-4-010](#src-4-010) | 4.md | 91–98 · Компания и контекст | 03–24 | Preserved as evidence; normalized in canonical sections |
| [SRC-4-011](#src-4-011) | 4.md | 99–107 · Дифференциаторы | 03–24 | Preserved as evidence; normalized in canonical sections |
| [SRC-4-012](#src-4-012) | 4.md | 108–117 · Краткое резюме | 77,119,128–132 | Preserved as evidence; normalized in canonical sections |
| [SRC-5-001](#src-5-001) | 5.md | 1–8 · Orior AI — Продуктовое описание сервиса | 01–13 | Preserved as evidence; normalized in canonical sections |
| [SRC-5-002](#src-5-002) | 5.md | 9–16 · 1. Обзор продукта и позиционирование | 25–53,54–60,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-5-003](#src-5-003) | 5.md | 17–27 · 2. Целевая аудитория | 03–24,43 | Preserved as evidence; normalized in canonical sections |
| [SRC-5-004](#src-5-004) | 5.md | 28–62 · 3. Ключевая функциональность | 25–53,54–60,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-5-005](#src-5-005) | 5.md | 63–80 · 4. Интеграции: MCP (AI-агенты) и API | 51–53,88–90,107,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-5-006](#src-5-006) | 5.md | 81–101 · 5. Тарифная сетка и модель монетизации | 23–24,79–80,111–115 | Preserved as evidence; normalized in canonical sections |
| [SRC-5-007](#src-5-007) | 5.md | 102–109 · 6. Технологии, экосистема и безопасность | 11,62,82,119–134 | Preserved as evidence; normalized in canonical sections |
| [SRC-5-008](#src-5-008) | 5.md | 110–116 · 7. Типовые сценарии использования (Use Cases) | 23–24,79–80,111–115 | Preserved as evidence; normalized in canonical sections |
| [SRC-6-001](#src-6-001) | 6.md | 1–2 · Snew.ai — Продуктовое описание сервиса | 01–13 | Preserved as evidence; normalized in canonical sections |
| [SRC-6-002](#src-6-002) | 6.md | 3–12 · 1. Обзор продукта | 25–53,54–60,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-6-003](#src-6-003) | 6.md | 13–25 · 2. Проблема и ценностное предложение (Value Proposition) | 23–24,79–80,111–115 | Preserved as evidence; normalized in canonical sections |
| [SRC-6-004](#src-6-004) | 6.md | 26–42 · 3. Ключевые функциональные возможности | 25–53,54–60,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-6-005](#src-6-005) | 6.md | 43–51 · 4. Как работает сервис (User Flow) | 25–53,54–60,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-6-006](#src-6-006) | 6.md | 52–74 · 5. Специализация по вертикалям e-commerce | 03–24 | Preserved as evidence; normalized in canonical sections |
| [SRC-6-007](#src-6-007) | 6.md | 75–82 · 6. Целевая аудитория | 03–24,43 | Preserved as evidence; normalized in canonical sections |
| [SRC-6-008](#src-6-008) | 6.md | 83–90 · 7. Бизнес-модель, права и условия использования | 78,93–95,109 | Preserved as evidence; normalized in canonical sections |
| [SRC-6-009](#src-6-009) | 6.md | 91–95 · 8. Конкурентные преимущества | 77,119,128–132 | Preserved as evidence; normalized in canonical sections |
| [SRC-7-001](#src-7-001) | 7.md | 1–8 · Orior AI — Детальное продуктовое описание | 01–13 | Preserved as evidence; normalized in canonical sections |
| [SRC-7-002](#src-7-002) | 7.md | 9–18 · 1. Что это за сервис | 03–24 | Preserved as evidence; normalized in canonical sections |
| [SRC-7-003](#src-7-003) | 7.md | 19–24 · 2. Миссия | 03–24,43 | Preserved as evidence; normalized in canonical sections |
| [SRC-7-004](#src-7-004) | 7.md | 25–60 · 3. Ключевые возможности | 25–53,54–60,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-7-005](#src-7-005) | 7.md | 61–75 · 4. Как это работает | 25–53,54–60,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-7-006](#src-7-006) | 7.md | 76–87 · 5. Технология | 11,62,82,119–134 | Preserved as evidence; normalized in canonical sections |
| [SRC-7-007](#src-7-007) | 7.md | 88–122 · 6. Тарифы и кредиты | 23–24,79–80,111–115 | Preserved as evidence; normalized in canonical sections |
| [SRC-7-008](#src-7-008) | 7.md | 123–135 · 7. Целевая аудитория | 03–24,43 | Preserved as evidence; normalized in canonical sections |
| [SRC-7-009](#src-7-009) | 7.md | 136–154 · 8. Интеграции и автоматизация | 51–53,88–90,107,125 | Preserved as evidence; normalized in canonical sections |
| [SRC-7-010](#src-7-010) | 7.md | 155–166 · 9. Дополнительная информация о компании | 03–24 | Preserved as evidence; normalized in canonical sections |
| [SRC-7-011](#src-7-011) | 7.md | 167–180 · 10. Ключевые преимущества (Value Proposition) | 77,119,128–132 | Preserved as evidence; normalized in canonical sections |

## B.3 Revision manifest and coverage (historical baseline v1.0/v1.1; see F.6 for v2.0)

| Source | Blob SHA | Lines (including terminal empty line) | Blocks |
| --- | --- | --- | --- |
| docs/unsort/1.md | d641f80ba51703db6d6bee413858f8cb1a8a9c5f | 296 | 18 |
| docs/unsort/2.md | 0229f9781038233512fbd0dca7448a740dff89d9 | 394 | 14 |
| docs/unsort/3.md | 717232c191a72387a9784a237369db168b67d4c1 | 217 | 12 |
| docs/unsort/4.md | 5fdc7b8db2a5d959992ffa0f97e289d2e6bfe035 | 117 | 12 |
| docs/unsort/5.md | c0ec73de97ea9f24a2d86c0a9afbdeb1f60da235 | 116 | 8 |
| docs/unsort/6.md | d24a6088ca763406b938ea74b1fba36391bb93dc | 95 | 9 |
| docs/unsort/7.md | af71e1b443fffd25e4aa74347dbc0b44446ce68e | 180 | 11 |

Verification method: all 7 source contents fetched, pinned blob SHA checked, original lines partitioned without gaps, reconstruction exact for every source before producing appendix. Source block coverage = 100% by reconstruction; this does NOT prove 100% atomized requirement coverage. Canonical IDs: 87 (64 approved functional IDs + 23 cross-cutting IDs), 10 ADR, 16 module-level and 11 cross-cutting proposed AC, 18 documented conflicts/distinctions, 15 open-question groups. Duplicates consolidated in normative text; exact duplicate count not measured. Second-pass semantic review is documented in appendices C–E. It checks source clauses by curated requirement groups and all source line ranges; no claim of independent reviewer certification or mathematically proven exhaustive unique-requirement coverage. No source document or code changes in this commit.


<a id="appendix-c"></a>

# Appendix C — Atomic semantic requirement registry (audit v1.0)

Нормативные уточнения к PART I–X. Старые ID сохраняются. Поздние явные решения ADR-018–031 и уточнение ADR-001 имеют приоритет над прежней интерпретацией; F дополняет матрицу. Не расширять утверждённый scope без согласования. CONFIRMED — требования, вытекающие из task.md и явно согласованного scope; конкретные реализации и параметры, не утверждённые основателем, PROPOSED/TBD. REFERENCE — не обязательство TEZSOT, DEPRECATED — заменённый контекст, не удаляемый из evidence. Каждая строка — выделенная смысловая группа (не утверждение, что в ней ровно одно логически неделимое требование). Никакие внешние benchmarks не становятся тарифами, SLA или реализованными интеграциями.

| ID | Status | Canonical § | Source exact range | Behavior / disposition | Acceptance or verification |
| --- | --- | --- | --- | --- | --- |
| PRD-401 | CONFIRMED / MUST | 10,14,17 | [1.md L13–72](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L13-L72); [3.md L12–27](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L12-L27); [5.md L17–27](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L17-L27); [6.md L75–82](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/6.md#L75-L82); [7.md L123–135](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L123-L135) | AI Commerce Platform for SMB; Content & UGC functional core; вторичные аудитории (авторы, агентства, SaaS, фотографы и команды) допустимы, но не меняют ICP. Продавец товаров и поставщик услуг — равноправные типы бизнеса. | Проверить лендинг, onboarding и каталог инструментов на наличие независимого сценария услуг. |
| UX-402 | CONFIRMED / MUST | 25,54,55 | [1.md L91–106](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L91-L106); [2.md L46–72](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L46-L72); [3.md L28–50](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L28-L50); [4.md L22–31](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L22-L31); [6.md L43–51](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/6.md#L43-L51); [7.md L61–75](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L61-L75) | Tool First: вход с фото, ссылки, текста, пресета или готового материала без обязательного Brand Kit, каталога и social account. Поддерживать флагманский commerce journey; прямые инструменты независимы. | Создать первый черновик фото без создания Brand или Product. |
| PRD-403 | CONFIRMED / MUST | 9,14,22 | [1.md L27–42](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L27-L42); [1.md L73–90](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L73-L90); [1.md L255–274](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L255-L274); [4.md L10–21](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L10-L21); [6.md L13–25](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/6.md#L13-L25) | Не обещать гарантированные продажи, ROAS, бесплатную рекламу, официальные партнёрства, отсутствие ошибок или исключительность рынка. Demo, target и live features различать. | Проверить публичные обещания против реестра подтверждённых интеграций. |
| PRD-404 | PROPOSED / SHOULD | 14,121 | [1.md L184–216](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L184-L216); [1.md L263–274](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L263-L274) | Локальный пилот: Reels, Telegram, outreach, микроавторы, партнёрские пилоты, лендинг; рубрики problem→solution, product-in-action, before/after, education, build in public, seller stories. Согласие участников и проверяемые кейсы. | Каждая рубрика содержит канал, цель, допустимое утверждение и способ измерения. |
| PRD-405 | TBD / gate | 11,62 | [1.md L155–183](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L155-L183); [1.md L275–296](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L275-L296) | Прежние UZ/RU слоганы, CTA и цвета сохранить как brand reference; главный слоган утверждён §11; юридическое имя, support и точные токены TBD. | До выпуска проверить утверждение сообщений, языков и CTA. |
| PRD-406 | DEPRECATED / replaced | 120,122 | [1.md L235–254](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L235-L254) | Исторические Intro V5.1, Add Product V2.1 и Product Editor V2.0 относятся к amediateam/demo; не переносить статус CI и реализации на новый репозиторий. Архитектура заменена ADR-009. | Реестр реализации формируется только после проверки кода текущего репозитория. |
| FR-407 | CONFIRMED / MUST | 33,43,125 | [1.md L91–125](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L91-L125); [2.md L75–105](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L75-L105); [3.md L61–66](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L61-L66) | Каталог различает товар, SKU и услугу; ручной ввод/фото/URL; название, описание, характеристики, цена, наличие, стоимость опциональны в зависимости от сущности; подтверждение продавцом. | Если URL только валидирован и не импортирован, UI не отображает придуманные данные. |
| FR-408 | PROPOSED / SHOULD | 33,43 | [1.md L109–112](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L109-L112); [3.md L61–66](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L61-L66); [3.md L142–152](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L142-L152) | Импорт внешнего каталога читает только разрешённые поля: ID, SKU/вариант, название, описание, изображения, цены, остатки. Сохранять provenance и изменения; read grant не даёт write grant. | При read-only подключении обновление карточки внешнего магазина отклонено. |
| BR-409 | CONFIRMED / MUST | 119 | [1.md L109–112](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L109-L112); [1.md L125–128](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L125-L128) | Валовая прибыль на единицу = цена − себестоимость; маржа = прибыль/цена×100 при цене >0 и известной себестоимости; не называть результат чистой прибылью. | Цена 100, себестоимость 60 → 40 и 40%; неизвестная себестоимость → unavailable. |
| FR-410 | CONFIRMED / MUST | 39,43 | [1.md L113–116](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L113-L116); [2.md L107–131](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L107-L131); [3.md L79–102](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L79-L102) | Предметная фотография, lifestyle, баннеры, UGC; создание по prompt, стилю и референсу, optional context; результаты соответствуют SKU. | Без required product image задача product-specific не стартует. |
| FR-411 | PROPOSED / SHOULD | 45,71,72 | [3.md L53–60](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L53-L60); [4.md L32–42](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L32-L42); [6.md L26–42](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/6.md#L26-L42) | Presets — версионируемые режиссёрские брифы света, кадра, кастинга, реквизита, материалов и ограничений; фильтры, curated collections, избранное, Combine нескольких стилей; prompt необязателен. | Выбор пресета без текста строит валидную задачу; конфликт Combine виден до запуска. |
| AI-412 | PROPOSED / SHOULD | 39,74 | [2.md L107–131](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L107-L131); [3.md L87–102](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L87-L102) | Capability registry различает входной формат, размер файла, aspect ratio, разрешение, max prompt, число refs и цену; UI ограничивает комбинации. Benchmark: JPG/PNG/WebP, 10/20 МБ, 5000 знаков, 6 refs — не фиксированные TEZSOT лимиты. | Невалидный размер, формат или лимит refs отклонён до резервирования. |
| FR-413 | PROPOSED / SHOULD | 39,49 | [2.md L107–131](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L107-L131) | Copy pose сохраняет постановку, при пустом prompt следует референсу; отдельный режим edit изменяет исходник, reference roles независимы; при несовместимости edit и character reference не игнорировать настройку молча. | Передача несовместимых параметров приводит к объяснимой ошибке или явному выбору режима. |
| FR-414 | PROPOSED / SHOULD | 39,45,47 | [3.md L38–78](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L38-L78); [4.md L32–48](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L32-L48); [6.md L26–42](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/6.md#L26-L42) | Массовая генерация по каталогу: выбор одного или группы SKU, единый стиль, независимые результаты и состояние на каждый SKU; проверка каждого варианта. | При ошибке одной позиции остальные результаты доступны, повтор затрагивает только выбранную позицию. |
| AI-415 | CONFIRMED / MUST | 43,77 | [2.md L93–98](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L93-L98); [3.md L103–125](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L103-L125); [6.md L52–74](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/6.md#L52-L74) | Проверять точность этикетки, геометрии, цвета, количества деталей, физического масштаба, фактуры, правдоподобия применения; контроль категории, особенно медицинских/косметических claims. | Результат с неверным логотипом/свойством отклонён до публикации. |
| FR-416 | CONFIRMED / MUST | 42 | [2.md L75–92](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L75-L92); [5.md L30–37](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L30-L37); [7.md L27–32](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L27-L32) | Создавать постоянного персонажа из описания, каталога или разрешённого портрета. Хранить профиль и историю; отличать одноразовый face reference от persistent ID. | Один герой повторно используется в двух проектах без повторной загрузки портрета. |
| FR-417 | PROPOSED / SHOULD | 42,74 | [2.md L86–92](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L86-L92) | Настройки персонажа: тон кожи, волосы, глаза, возрастная группа, телосложение; поддерживаемые ракурсы; 1–3 портрета одного человека — benchmark, точный лимит TBD. | Вход с несколькими разными лицами требует исправления, не создаёт смешанную идентичность. |
| AI-418 | CONFIRMED / MUST | 42,77 | [2.md L86–98](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L86-L98); [2.md L160–171](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L160-L171); [5.md L30–37](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L30-L37); [7.md L76–87](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L76-L87) | Проверять face, hair, eyes, style, jewelry matching; фиксировать разрешённые изменения одежды/образа; не обещать идеальную идентичность. | Портрет, профиль, иной свет и видео проверены на drift, замечания сохраняются. |
| FR-419 | CONFIRMED / MUST | 35,42 | [2.md L30–72](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L30-L72); [5.md L43–51](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L43-L51); [5.md L110–116](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L110-L116); [7.md L25–60](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L25-L60) | UGC: talking head, showcase, product-in-hand, распаковка, реакция, lifestyle, fashion, dance, серийный контент и несколько героев; товары/персонажи повторно используемы и независимы. | Создать серию с одним героем и разными SKU, затем тот же SKU с другим героем. |
| FR-420 | CONFIRMED / MUST | 40 | [2.md L132–171](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L132-L171); [5.md L43–48](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L43-L48); [7.md L40–46](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L40-L46) | Видео из текста, утверждённого кадра, персонажа/товара или motion reference; длительность/аудио/разрешение проверять по модели; для длинного сюжета несколько клипов. | Согласованный стартовый кадр используется без скрытой повторной композиции. |
| AI-421 | PROPOSED / SHOULD | 40,69,74 | [2.md L140–171](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L140-L171) | Реестр видео различает generation audio, narration input, motion transfer, max refs и влияние refs на стартовый кадр/весь клип; 11 вариантов Orior не равны числу поставщиков TEZSOT. | Модель без audio не предлагается для обязательной речи; quote обновляется при смене длительности. |
| FR-422 | CONFIRMED / MUST | 41,42 | [2.md L160–171](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L160-L171); [2.md L366–380](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L366-L380); [5.md L43–48](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L43-L48) | Voice catalog хранит язык, акцент, sample; persistent voice, clone с согласием, narration audio, lip sync; тест UZ/RU речи; отзыв разрешения прекращает новые использования. | Тест речи с названием бренда и топонимом проходит ручную проверку носителя. |
| FR-423 | PROPOSED / SHOULD | 48,50 | [2.md L75–105](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L75-L105); [2.md L285–326](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L285-L326); [3.md L73–78](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L73-L78) | Media Library сохраняет файлы, исходники, результаты, job status, стоимость, ошибки, версии, права, source; результаты API/MCP доступны тому же workspace. | Материал, созданный разрешённым API, появляется в той же библиотеке. |
| DATA-424 | PROPOSED / SHOULD | 48,94 | [2.md L99–105](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L99-L105); [2.md L343–359](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L343-L359); [3.md L180–190](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L180-L190) | Удаление Character, Product, Asset, SocialConnection, Board и Account имеет отдельную область и предупреждение. Профиль/токены удаляются по политике, опубликованные/выгруженные копии не исчезают автоматически. | UI перед удалением перечисляет зависимые данные и внешние копии; журнал подтверждает фактический результат. |
| FR-425 | PROPOSED / SHOULD | 37,60 | [3.md L73–78](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L73-L78); [4.md L22–42](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L22-L42); [6.md L43–51](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/6.md#L43-L51) | Board/Campaign: исходники, предложения агента, версии, сравнение, правки товара, модели, формата, стиля и утверждение конкретной версии; collaboration semantics TBD. | Утверждённый материал не заменяется новой генерацией без повторного review. |
| FR-426 | CONFIRMED / MUST | 33,47,73 | [3.md L61–72](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L61-L72); [4.md L43–48](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L43-L48); [6.md L43–51](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/6.md#L43-L51) | Brand Kit хранит и применяет опциональный каталог, палитру, tone, контекст и прошлые решения; разные бренды не смешиваются; источник и версия данных видимы. | Изменение Brand A не меняет генерацию Brand B и не требует профиля при Tool First. |
| FR-427 | CONFIRMED / MUST | 36,46,59 | [3.md L67–78](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L67-L78); [4.md L22–48](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L22-L48); [6.md L26–42](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/6.md#L26-L42) | AI Creative Agent рекомендует контент по каталогу, календарю, пробелам, доступной статистике; может начинать черновики по разрешённой политике, не выдумывает сигналы. | При отсутствии трафика или conversion data агент обозначает гипотезу, не заявляет измеренный рост. |
| FR-428 | PROPOSED / SHOULD | 45,123 | [2.md L204–217](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L204-L217); [7.md L114–122](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L114-L122) | Опциональная Community и UGC reaction library: preview, отдельный opt-in sharing, templates, reporting/blocking/moderation, отдельные загрузки или архив; лицензии клипов и героев проверяются. | Приватная генерация не появляется в галерее автоматически; report доступен при публичном sharing. |
| FR-429 | CONFIRMED / MUST | 46,59 | [2.md L174–181](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L174-L181); [3.md L67–78](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L67-L78); [5.md L52–62](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L52-L62); [7.md L47–52](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L47-L52) | Content Planner: календарь неделя/месяц/квартал, ideas, prompt/caption/hashtags, даты, локальное время, версии и назначения; планирование отдельно от отправки. | Черновик на календаре без grant и утверждения не публикуется. |
| FR-430 | CONFIRMED / MUST | 51,52 | [2.md L172–201](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L172-L201); [5.md L52–62](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L52-L62); [7.md L47–60](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L47-L60) | Публикация сразу/по расписанию, один или несколько разрешённых аккаунтов; independent destination status, ссылка и ошибка, проверка формата, подписи, обложки, маркировки. | При Instagram success/TikTok failure повтор не дублирует Instagram. |
| INT-431 | PROPOSED / SHOULD | 51,52,89 | [2.md L182–201](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L182-L201); [3.md L142–152](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L142-L152) | Per-channel capability matrix: фото count, video duration/type, caption length, mentions, covers, privacy, AI disclosure, music options, collaboration; предусмотреть отдельные версии вместо тихого crop/truncate. | Если caption превышает ограничение одного канала, UI предлагает исправить эту версию. |
| INT-432 | PROPOSED / SHOULD | 51,89 | [2.md L174–181](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L174-L181); [2.md L246–259](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L246-L259); [2.md L335–359](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L335-L359) | OAuth/разрешения, account-level limits, revoke; связь аккаунта и персонажа опциональна; точные max accounts, lead time и стоимость не импортируются из Orior. | Отозванный токен до scheduled time блокирует отправку и даёт actionable status. |
| FR-433 | CONFIRMED / MUST | 44,52 | [1.md L117–128](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L117-L128); [1.md L144–154](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L144-L154); [1.md L255–262](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L255-L262) | Рекламная кампания из утверждённого контента: аккаунт, цель, креатив, бюджет, согласие; Meta и другие адаптеры только по официальным доступам; отчёт о результате. | Без подтверждённого бюджета/политики внешнего списания нет. |
| FR-434 | CONFIRMED / MUST | 43,116 | [1.md L121–128](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L121-L128); [1.md L144–154](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L144-L154) | Мобильная landing/storefront, фото, описание, цена, наличие, checkout; заказ, lead, service booking, способы оплаты; продавец контролирует опубликованную версию. | Недоступный SKU/занятый слот не подтверждается как доступный. |
| BR-435 | PROPOSED / SHOULD | 113 | [1.md L121–128](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L121-L128); [1.md L129–143](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L129-L143) | Платёжное событие проверяется через доверенный callback/reconciliation; сумма, валюта и order reference должны совпадать; refund/chargeback отдельно, комиссия не утверждена. | Несовпадающая сумма или повтор callback не меняет paid ledger повторно. |
| FR-436 | CONFIRMED / MUST | 53,119 | [1.md L125–128](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L125-L128); [1.md L217–234](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L217-L234); [2.md L366–380](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L366-L380); [3.md L191–205](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L191-L205) | Analytics показывает фактические заказы/заявки, выручку, ad spend, себестоимость и credits; A/B и attribution имеют источники, период и ограничения; отсутствие данных ≠ ноль. | Дубликат события не увеличивает paid orders; при отсутствии разрешения метрика unavailable. |
| PRD-437 | PROPOSED / SHOULD | 119,121 | [1.md L217–234](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L217-L234); [2.md L366–380](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L366-L380); [3.md L191–205](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L191-L205) | Метрики пилота: acquisition/CPL/CAC, first valid input, time-to-first accepted asset, repeat use, accepted/completed, net credits/accepted, human edit time, ошибки SKU, delivery, GMV/paid orders, conversion; North Star sales-oriented; exact event TBD; content metrics proxy. | Отчёт раздельно показывает content activation и confirmed sale; численные цели не придуманы. |
| BR-438 | CONFIRMED / MUST | 23,111,112 | [1.md L129–143](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L129-L143); [2.md L218–245](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L218-L245); [3.md L153–171](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L153-L171); [5.md L81–94](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L81-L94); [7.md L88–113](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L88-L113) | Hybrid monetization: подписки, free entry, credits/top-up, commission и enterprise; первый товар без подписки — прежний оффер для проверки, не тариф; ad spend, fees и taxes раздельны. | На экране покупки каждая составляющая цены выделена, без обещания бесплатной рекламы. |
| BR-439 | TBD / gate | 111,115 | [2.md L222–245](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L222-L245); [3.md L153–171](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L153-L171); [4.md L82–90](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L82-L90); [5.md L81–101](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L81-L101); [6.md L83–90](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/6.md#L83-L90); [7.md L88–113](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L88-L113) | Периоды оплаты, annual discount, free grants, quotas, concurrency, account limits, renewal/cancel, rollover, refund и entitlement требуют решения; цены Orior/Snew сохраняются как benchmarks. | Ни одна конкурентная цена, скидка или лимит не попадает в live TEZSOT config без утверждения. |
| BR-440 | PROPOSED / SHOULD | 79,114 | [2.md L246–275](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L246-L275); [3.md L172–179](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L172-L179) | Quote до действия; цена зависит от модели, разрешения, длительности, операции, start frame, destinations, channel/API tier и иных поддерживаемых параметров. Отдельный учёт cost provider и user credits. | Смена модели/параметра инвалидирует quote; до новой цены подтверждение недоступно. |
| BR-441 | PROPOSED / SHOULD | 76,114 | [2.md L276–284](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L276-L284); [3.md L172–179](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L172-L179); [5.md L95–101](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L95-L101); [7.md L97–113](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L97-L113) | Резерв и списание идемпотентны; технический отказ/cancel в очереди освобождает резерв или компенсирует списание; blocked before start не оплачивается; неудовлетворённость результатом не равна technical failure; политика денег отдельно. | Сетевой повтор, отмена и ошибка не создают двойного debit; partial delivery компенсируется только по неудачным направлениям согласно утверждённой политике. |
| BR-442 | TBD / gate | 114,115 | [2.md L235–259](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L235-L259); [7.md L97–113](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L97-L113) | Раздельные buckets подписочных/купленных кредитов, срок и порядок потребления, free web vs mobile, API costs, recurring social account fee и insufficient-balance behavior — TBD; референсный порядок subscription first сохранён. | Проверить rollover и expiry по утверждённым условиям, а не по чужому плану. |
| INT-443 | PROPOSED / SHOULD | 88 | [2.md L285–326](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L285-L326); [5.md L63–80](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L63-L80); [7.md L136–154](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L136-L154) | Public REST/MCP: чтение account/models/quote, refs, создание jobs, status, signed callbacks, publishing, scoped access. 202 job ID, Idempotency-Key, rate limit. OAuth и ключи возможны; API endpoints Orior — не контракт TEZSOT. | Read-only агент получает quote, но не генерирует и не публикует; revoked grant сразу блокирует действие. |
| SEC-444 | PROPOSED / SHOULD | 30,88,93 | [2.md L294–326](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L294-L326); [5.md L72–80](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L72-L80) | Раздельные read/generate/social permissions, per-key/per-connection месячный budget, dashboard и отзыв, audit; единый личный баланс не означает одинаковые полномочия всех подключённых клиентов; team shared balance — только исторический/future candidate. | При достижении лимита действие отклонено; read запросы остаются допустимыми при read grant. |
| AI-445 | PROPOSED / SHOULD | 70,75,76 | [2.md L310–326](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L310-L326); [3.md L172–179](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L172-L179) | Job lifecycle с provider attempts, polling/webhook, bounded retry/fallback, correlation и reconciliation. Не считать HTTP 202 готовым результатом, не делать новый billable job при сетевой неопределённости. | Timeout после принятия запроса восстанавливается по operation ID; отсутствует повторное списание. |
| SEC-446 | CONFIRMED / MUST | 78,94 | [2.md L329–342](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L329-L342); [3.md L180–190](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L180-L190); [4.md L76–81](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L76-L81); [5.md L102–109](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L102-L109) | Проверяемые права на фото, логотипы, музыку, видео, голос и идентичность. Согласие для аватаров/двойников/клонирования; запрет выдавать синтетический отзыв за реальный, соблюдать требования маркировки и рекламы. | Без согласия портрет/voice clone не запускается; синтетический отзыв нельзя маркировать как проверенный клиентский. |
| SEC-447 | TBD / gate | 78,94,109 | [2.md L335–359](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L335-L359); [3.md L180–190](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L180-L190) | Политики minors, age gate, moderation, лицензионные исключения, обработка биометрии, сроки удаления и subprocessors утверждаются до запуска; Flexible mode и правовые обещания конкурентов не наследуются. | Перед live launch оформлены policy/consent/retention; запрос удаления проверяется по категориям данных. |
| DATA-448 | PROPOSED / SHOULD | 91,94 | [2.md L343–359](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L343-L359); [3.md L180–190](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L180-L190) | Раздельный retention для temporary upload, persistent reference, face/voice model, outputs, tokens, account data, payment records и analytics; export/delete workflow. Чужие сроки 7/30/90 дней и 7 лет только evidence. | Удаление временного файла не стирает легитимный persistent reference без явного правила. |
| SEC-449 | TBD / gate | 50,94 | [2.md L329–334](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L329-L334); [3.md L180–190](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L180-L190); [4.md L76–81](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L76-L81); [6.md L83–90](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/6.md#L83-L90) | Коммерческие права, эксклюзивность, лицензии video/voice/UGC clips и условия AI-провайдеров проверяются отдельно; no-training guarantee не утверждена. | При экспорте указаны применимые права; маркетинг не обещает эксклюзивное владение всеми типами результата. |
| INT-450 | TBD / gate | 89,107 | [1.md L144–154](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L144-L154); [3.md L142–152](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L142-L152); [4.md L43–48](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L43-L48); [4.md L91–98](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L91-L98); [5.md L81–101](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L81-L101) | Click — кандидат; Meta/Telegram — направления; Stripe, Shopify, Nuvemshop, WooCommerce и внешние AI/MCP clients — только reference/candidates. Проверка scope, доступности, договоров и географии обязательна. | Нет fake provider integration в документации или UI; статус verified только при наличии доказательства. |
| NFR-451 | PROPOSED / SHOULD | 62,63,97 | [1.md L173–183](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L173-L183); [1.md L235–254](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L235-L254); [2.md L235–245](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L235-L245); [5.md L102–109](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L102-L109) | Mobile-first, естественные материалы, reduced motion; адаптивные интерфейсы, физические device tests; долгие jobs async. Численные времена генераций из Orior не SLA. | Browser CI не заменяет camera/gallery и реальные device tests. |
| I18N-452 | CONFIRMED / MUST | 100–109 | [1.md L1–12](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L1-L12); [1.md L184–196](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L184-L196); [2.md L174–181](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L174-L181); [3.md L30–37](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L30-L37) | Одна глобальная платформа и БД, .uz/.com, поддержка UZ/RU/EN и добавления языков, региональная конфигурация валют, времени, оплаты, доступности. Международная legal assessment не отменена. | Один аккаунт видит свои assets на обоих доменах; timezone +05:00 корректно отображён для Ташкента. |
| NFR-453 | PROPOSED / SHOULD | 128 | [2.md L360–380](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L360-L380); [3.md L191–205](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L191-L205) | Пилот проверяет идентичность, сложные SKU, motion, локализацию, публикацию и экономику. Сравнить портрет/профиль/разный свет, один кадр с двумя видео, реальные ссылки и accepted asset cost. | В отчёте есть числитель и знаменатель каждой метрики; результаты не выдуманы. |
| INT-454 | REFERENCE / not normative | 69,74 | [2.md L140–159](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L140-L159); [7.md L76–87](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L76-L87) | Каталог Orior: 11 вариантов в §5; 7 engines в 7.md. Все model/duration/resolution/audio/price rows сохранены в A. Не задают список моделей или цены TEZSOT. | Сверить исходную таблицу и capability registry proposal; live registry TBD. |
| INT-455 | REFERENCE / not normative | 51,52 | [2.md L182–201](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L182-L201); [5.md L52–62](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L52-L62); [7.md L47–52](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L47-L52) | Orior: Instagram 1–10 фото/2200, TikTok 4–10/2200, YouTube 1–10/5000, Threads 1–10/500, X 1–4/280; durations, cover, duet/stitch, privacy — оригинальные значения в A; Snapchat не подтверждён API. | Ни один из этих лимитов не объявлен собственным контрактом TEZSOT. |
| BR-456 | REFERENCE / not normative | 111,115 | [2.md L222–245](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L222-L245); [5.md L81–101](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L81-L101); [7.md L88–113](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L88-L113) | Orior benchmark: €0/15/39/99; 60/250/750 monthly credits, 1/3/10/30 characters, 1/5/20/50 products; web/API concurrency, RPM, social accounts, annual prices и iOS/free discrepancies — evidence only. | Все таблицы A сохранены; суммы не попадают в TEZSOT тарифы. |
| BR-457 | REFERENCE / not normative | 114 | [2.md L246–284](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L246-L284); [5.md L95–101](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L95-L101); [7.md L97–113](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L97-L113) | Orior benchmark: web/API image 1/2 и 2/3, social 1 или X link 3, extra account 50/30d, catalog character 2, campaign examples 20/36/56 credits. Нет переноса чисел в TEZSOT. | Проверить разделение reference pricing и product billing. |
| BR-458 | REFERENCE / not normative | 111,114 | [3.md L153–179](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L153-L179); [4.md L82–90](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L82-L90); [6.md L83–90](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/6.md#L83-L90) | Snew benchmark: $35/$99, $31/$79 annual monthly equivalents, 2000/5000 credits, 330 images/65 videos estimates, 6/10/6 preset anomaly, 720 credits / 30 accepted = 24. Annual mismatch сохранён. | Отметить неподтверждённые debit, annual total и video entitlement. |
| FR-459 | REFERENCE / not normative | 45,123 | [2.md L208–217](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L208-L217); [7.md L114–122](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L114-L122) | Orior UGC Kit: 300 clips, 5 creators, 7 reactions, 1080p, 2–5s, no text/audio/watermark; recurring offer €39/€99 и lifetime access различаются. | Не обещать собственный пакет такого объёма, цену или лицензию. |
| PRD-460 | REFERENCE / not normative | 22,133 | [4.md L91–98](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L91-L98); [5.md L1–16](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L1-L16); [6.md L3–12](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/6.md#L3-L12); [7.md L155–166](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L155-L166) | Внешняя история компаний, founders, контакты, revenue/user estimates, location, team и slogans — только historical evidence, не факты о TEZSOT. | В публичном описании TEZSOT нет чужих юридических лиц или метрик. |
| SEC-461 | REFERENCE / not normative | 94,109 | [2.md L343–359](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L343-L359); [3.md L180–190](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L180-L190) | Orior retention temporary 7d, account 30d, payment 7y; Snew 90d funnel events, draft terms и no unconditional training guarantee; внешние processors сохранены в A. | Не применять чужие сроки или условия автоматически. |
| INT-462 | REFERENCE / not normative | 88 | [2.md L294–326](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L294-L326); [5.md L67–80](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L67-L80); [7.md L136–154](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L136-L154) | Orior /api/mcp, /api/v1, GET /account,/models, POST /quote,/images,/videos,/social/posts и clients ChatGPT/Claude/Grok/VS Code/Hermes — примеры внешнего API, не существующие endpoints TEZSOT. | Не публиковать их как интеграции или API документацию TEZSOT. |
| PRD-463 | REFERENCE / not normative | 21,77 | [2.md L46–72](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L46-L72); [3.md L126–141](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L126-L141); [4.md L49–67](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L49-L67); [5.md L110–116](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L110-L116) | Примеры термокружки, парфюма, одежды, напитка, reaction hook, travel/lifestyle, app promotion и конкретные named styles сохранены; это иллюстрации, не подтверждённые результаты или гарантии. | При использовании примеров обозначить demo; источник и prompt доступны. |
| PRD-464 | REFERENCE / not normative | 01,133 | [2.md L381–394](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L381-L394); [3.md L206–217](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L206-L217); [4.md L108–117](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L108-L117); [7.md L167–180](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L167-L180) | Внешние источники и границы проверки (без платных генераций, реальных постов, live tests) сохраняются как доказательная база, не текущая верификация сторонних API. | Не превращать маркетинговые claims в confirmed implementation. |

<a id="appendix-d"></a>

# Appendix D — Acceptance coverage and proposed implementation contracts

## D.1 Acceptance per approved sub-capability

Каждый FR-101–114, FR-201–216 и FR-301–318 имеет отдельный проверяемый сценарий. Все AC ниже PROPOSED tests for CONFIRMED functional scope; отсутствие интеграции или юридического разрешения — release blocker, а не основание подменить MVP фиктивным success. AC-001–016 и AC-101–111 из §125/127 сохранены; новые AC-601–818 не конфликтуют с ними.

| Acceptance ID | Requirement / module | Given | When | Then |
| --- | --- | --- | --- | --- |
| AC-601 | FR-101 / MOD-005 | Разрешённый каталог | Выбрать доступный образ | Профиль создаётся или выбирается; лицензия и ограничения видны. |
| AC-602 | FR-102 / MOD-005 | Текстовое описание внешности | Сгенерировать и сохранить образ | Получен уникальный Character с ID и refs. |
| AC-603 | FR-103 / MOD-005 | Портрет и доказанное согласие | Создать аватар | Профиль связан с consent; без согласия отказ. |
| AC-604 | FR-104 / MOD-005 | Сотрудник дал разрешение на цифровой двойник | Создать профиль двойника | Профиль scoped по purpose и субъекту; отзыв запрещает новые задачи. |
| AC-605 | FR-105 / MOD-005 | Один утверждённый Character | Создать портрет и профиль при другом свете | Результаты имеют общий ID и проходят review идентичности. |
| AC-606 | FR-106 / MOD-007 | Голос закреплён за героем | Создать два ролика | Оба используют утверждённый voice reference, изменение явно согласуется. |
| AC-607 | FR-107 / MOD-007 | Запись и подтверждённое согласие владельца | Запросить clone | Clone доступен только в разрешённой области; revoked consent блокирует задачу. |
| AC-608 | FR-108 / MOD-004/007 | Текст, голос и герой | Сгенерировать talking head | Клип содержит речь и проходит проверку lip sync. |
| AC-609 | FR-109 / MOD-004 | Подтверждённый SKU и герой | Создать product-in-hand | Пропорции, логотип, хват и свойства сверены. |
| AC-610 | FR-110 / MOD-004 | Выбран lifestyle/cinematic brief | Создать сцену | Композиция соответствует brief; synthetic nature не скрыта там, где требуется disclosure. |
| AC-611 | FR-111 / MOD-004 | Два профиля и раздельные реплики | Создать сцену | Каждый герой сохраняет свою внешность и voice mapping. |
| AC-612 | FR-112 / MOD-004 | Серия с утверждёнными героями | Добавить эпизод | Используются сохранённые refs, continuity и версии. |
| AC-613 | FR-113 / MOD-004/005 | Регион и язык выбраны | Адаптировать материал | Локализация проверяема, факты и идентичность сохраняются. |
| AC-614 | FR-114 / MOD-005 | Бизнес и разрешённый герой | Назначить амбассадора | Связь сохраняется и повторно используется в кампаниях. |
| AC-701 | FR-201 / MOD-013 | Цель бизнеса и аудитория | Запросить стратегию | Результат содержит темы, цели и предположения, без выдуманных данных. |
| AC-702 | FR-202 / MOD-006/013 | Brief или опциональный brand | Запросить идеи | Идеи доступны для редактирования и привязки к кампании. |
| AC-703 | FR-203 / MOD-011 | Timezone и даты выбраны | Сформировать календарь | Записи отображаются в правильных датах; план не означает отправку. |
| AC-704 | FR-204 / MOD-012 | Материал и два канала | Адаптировать | Каждый вариант валиден для своего канала; оригинал сохранён. |
| AC-705 | FR-205 / MOD-006 | Подтверждённые факты о товаре | Создать copy | Редактируемые caption, CTA и хештеги без ложных свойств. |
| AC-706 | FR-206 / MOD-006 | Утверждённый текст и target locale | Локализовать | Смысл, claims и обязательные предупреждения сохранены. |
| AC-707 | FR-207 / MOD-012 | Пользователь уполномочен | Подключить и затем отозвать social account | Grant проверен, после revoke отправка запрещена. |
| AC-708 | FR-208 / MOD-012 | Утверждённая версия и действующий grant | Опубликовать | Возвращён фактический per-channel status и external ID/link при наличии. |
| AC-709 | FR-209 / MOD-012 | Утверждённое расписание и timezone | Наступило время | Одна отправка по разрешённой версии; expired grant → failed/blocked. |
| AC-710 | FR-210 / MOD-009/012 | Есть draft версии V1 и V2 | Утвердить V1 | Публикация использует V1; V2 не наследует approval. |
| AC-711 | FR-211 / MOD-013 | Есть цель и набор assets | Собрать campaign | Связанные материалы, варианты и destinations доступны вместе. |
| AC-712 | FR-212 / MOD-013 | Политика разрешает генерацию, но не публикацию | Autopilot предлагает выпуск | Генерация в лимите; отправка блокирована до grant. |
| AC-713 | FR-213 / MOD-016 | Канал предоставляет метрики | Импортировать | Сохраняются source/time; неизвестные метрики не превращаются в 0. |
| AC-714 | FR-214 / MOD-013/016 | Известны результаты вариантов | Запросить optimization | Рекомендация указывает evidence и ограничения. |
| AC-715 | FR-215 / MOD-014/016 | Есть два креатива и одна цель | Запустить разрешённый тест | Варианты и распределение прослеживаются; не заявляется causal lift без данных. |
| AC-716 | FR-216 / MOD-016 | Выбран период отчёта | Сформировать report | Показаны метрики, источники, пробелы и рекомендации. |
| AC-801 | FR-301 / MOD-015 | Есть товар и услуга | Добавить каталог | Два типа сущностей доступны без обязательного SKU для услуги. |
| AC-802 | FR-302 / MOD-015 | URL, фото или ручной ввод | Добавить позицию | Источник и проверенные поля сохранены; ошибки видимы. |
| AC-803 | FR-303 / MOD-015 | Черновик каталога | Сгенерировать описание | Продавец утверждает факты и цену, AI не публикует автоматически. |
| AC-804 | FR-304 / MOD-015 | Подтверждённые данные и assets | Собрать landing | Preview и версия страницы доступны до публикации. |
| AC-805 | FR-305 / MOD-015 | Несколько опубликованных позиций | Открыть storefront | Доступные товары и услуги отображаются с актуальными данными. |
| AC-806 | FR-306 / MOD-015 | Доступная позиция | Отправить checkout | Создан один заказ с подтверждённой суммой и контактами. |
| AC-807 | FR-307 / MOD-015 | Подключён разрешённый provider | Получен signed callback | Проверенная оплата отражена один раз. |
| AC-808 | FR-308 / MOD-015 | Существует заказ | Изменить допустимый статус | Переход зафиксирован, недопустимый переход отклонён. |
| AC-809 | FR-309 / MOD-015 | Форма заявки заполнена | Отправить lead | Одна заявка в соответствующем workspace, источник и статус сохранены. |
| AC-810 | FR-310 / MOD-014 | Утверждённый asset и цель | Собрать ad draft | Кампания готова к review, без фактического расхода. |
| AC-811 | FR-311 / MOD-014 | Meta grant и согласованный бюджет | Запустить разрешённую кампанию | External ID/status доступны, ошибки не маскируются. |
| AC-812 | FR-312 / MOD-014 | Выбран другой рекламный канал | Проверить capability | При отсутствии integration явный unavailable/export, без ложного запуска. |
| AC-813 | FR-313 / MOD-014 | Бюджет/лимит утверждён | Попытаться превысить | Новая инициированная операция блокируется; внешние фактические расходы reconciled. |
| AC-814 | FR-314 / MOD-016 | Разрешён tracking и событие имеет ID | Получить повтор события | Одна запись конверсии, source/consent проверены. |
| AC-815 | FR-315 / MOD-014 | Есть данные кампании и policy | Оптимизировать | Рекомендация видима; изменение расхода только в grant. |
| AC-816 | FR-316 / MOD-016 | Известны продажи, расходы, себестоимость | Открыть dashboard | Валовая и прочие категории различимы; пробелы отмечены. |
| AC-817 | FR-317 / MOD-016 | Есть campaign/creative и conversion IDs | Построить attribution | Связи и метод показаны; неподтверждённые конверсии не приписаны. |
| AC-818 | FR-318 / MOD-015 | Услуга и доступный слот | Два клиента выбирают один слот | При capacity=1 подтверждается максимум одна запись; правила отмены TBD. |

## D.2 Proposed architecture decisions and invariants (not separately founder-approved)

Read with ADR-024 personal owner, ADR-023 gateway and ADR-028 MCP First. Prior candidates do not establish mandatory team membership/public API.

| ID | Decision / boundary | Verification |
| --- | --- | --- |
| ADR-011 | PROPOSED: Laravel core is authoritative for workspace, grants, catalog, version metadata, credits, commerce and publication intent. Microservices handle compute, provider orchestration, media processing, outbound delivery and analytics; no service may mutate another module's records directly. | Contract tests prohibit direct cross-domain writes; core reconciles verified external events. |
| ADR-012 | PROPOSED: Single global platform/database does not require one process. Use logical schema/module ownership in shared PostgreSQL, service identities, outbox/inbox and stateless scalable workers. No separate regional data stores without explicit approval. | Cross-domain access same account; tenant isolation tested; no region forks. |
| ADR-013 | PROPOSED: transactional ledger and order/payment state with unique operation keys; queue at-least-once delivery is expected, consumer dedup required; do not promise exactly-once transport. | Duplicate message/callback and retry produce one business effect. |
| ADR-014 | PROPOSED: external actions require scoped permission, approved version and budget policy; evaluate grants both at scheduling and execution. Emergency disable prevents future jobs. | Revoked/expired grant blocks scheduled operation before dispatch. |
| ADR-015 | PROPOSED: model/channel capability registry is server-controlled and versioned, provider changes do not mutate old quotes or successful assets. | Unsupported format rejected; historical quote preserved. |
| ADR-016 | PROPOSED: signed and expiring cross-domain authentication flow or centralized identity broker; no shared cookies across unrelated registrable domains, no bearer credentials in URL. | Same authorized account without token leakage; sessions can be revoked. |
| ADR-017 | PROPOSED: explicit release gates for legal consent, content licensing, provider permissions, regional payment settlement and privacy; legal conflicts escalate before market activation. | No live enable flag without release evidence. |

## D.3 Proposed ownership / integration contracts

| Domain owner | Owns | Command / result boundary | Critical invariant |
| --- | --- | --- | --- |
| Identity / Workspace | User, Personal Workspace, Grant, Consent (Membership only future candidate) | authorize / revoke / policy snapshot | Every command verifies tenant and scope; consent separate from account ownership and grants; membership only future candidate. |
| Catalog / Brand | Product, SKU, Service, Brand | import draft / verify / publish version | Source provenance; price/stock never invented. |
| Creative Core | Project, Board, Generation intent, Asset version | quote / request generation / approve version | Approved version immutable; source refs versioned. |
| AI Gateway / Workers | ProviderAttempt, job execution metadata | execute job / report success or failure | No wallet mutations; provider external ID and retries reconciled. |
| Media Processor | Technical object metadata / renditions | validate / transcode / render preview | Object access scoped; original not overwritten. |
| Billing | Quote, Reservation, Ledger, Subscription, Entitlement | reserve / capture / release / refund | Atomic balance, idempotent operation, separate cash and credits. |
| Publishing | Publication intent and DestinationDelivery | schedule / dispatch / reconcile | Immutable approved version, each destination dedup key. |
| Ads | AdAccount, AdCampaign, budget policy, external IDs | prepare / approve / launch / sync | Budget and provider permissions enforced; actual external spend reconciled. |
| Commerce | Order, Payment, Refund, Lead, Booking | checkout / payment event / book | Verified payment; inventory/capacity consistency. |
| Analytics | Normalized event and metric projections | ingest / dedup / report | Not authority for orders/ledger; missing metrics remain unknown. |
| Regional Config | Locale, currency, provider flags, legal version | read effective config / change via admin | One global identity; versioned regional policy. |

## D.4 Proposed state transition tables

| Machine | From → To | Guard / side effect | Failure / retry |
| --- | --- | --- | --- |
| Generation | draft → quoted → queued | Valid input, capabilities, permission and quote; reserve once | Expired quote → re-quote; rejected input no debit |
| Generation | queued → processing → succeeded | Worker lease; provider result stored; settle once | Timeout → reconcile; compatible fallback only under policy |
| Generation | queued → canceled; processing → failed | Allowed cancellation or terminal failure; release/compensate | No duplicate refund; running cancellation capability-dependent |
| Asset review | draft → in_review → approved/rejected | Owner/scoped version approval; no mandatory team reviewer | New version resets approval |
| Publication | draft → scheduled → dispatching | Approved version, valid grant, channel validation | Revoked grant → blocked; no hidden late dispatch |
| Destination | pending → sent/failed/unknown | External result ID and signed/reconciled status | Unknown → reconcile; retry only eligible failed destination |
| Publication aggregate | dispatching → succeeded/partial/failed | Derived from all destination states | Partial includes links and errors; never re-send success blindly |
| Ads | draft → approved → submitted → active/rejected | Approved creative and budget, provider acknowledgement | Unknown external state → reconcile; no silent duplicate spend |
| Order | draft → pending → confirmed/canceled | Validated SKU/service, amount, availability | Stock/capacity conflict → reject or update draft |
| Payment | pending → paid/failed → refunded (partial/full) | Verified provider event; amount/currency/order match | Duplicate ignored; mismatch flagged |
| Booking | requested → held → confirmed/canceled/expired | Capacity/availability transaction; policy TBD | Competing request cannot overbook; release hold |
| Credit reservation | reserved → captured/released; captured → compensated | Unique operation ID, atomic ledger; refund policy | No direct balance rewrite or double compensation |

## D.5 Proposed API / event envelope

Internal REST design candidates; external MCP priority. No public API/SDK launch commitment.

All paths and fields below are design candidates, not deployed endpoints. HTTP semantics: validation errors before reservation; 202 for async accepted job, never implies completion; authorization scoped to workspace. OpenAPI contract and error enum must be reviewed before implementation.

| Operation | Illustrative input | Illustrative result / constraints |
| --- | --- | --- |
| POST /v1/quotes | tool, model capability version, params, ref IDs, workspace | quote_id, credit cost, currency if money, expiry, input hash; no charge |
| POST /v1/generations | quote_id, input, idempotency key | 202 generation_id, state; reservation and intent atomically linked |
| GET /v1/generations/{id} | workspace grant | state, attempts summary, safe errors, result IDs |
| POST /v1/generations/{id}/cancel | operation key | accepted/unsupported/terminal; no fabricated cancellation |
| POST /v1/assets/{id}/approve | version_id, reviewer grant | approval tied to version |
| POST /v1/publications | approved version, destinations, schedule, grant | publication_id + destination IDs, quote if billable |
| POST /v1/ads/campaigns | approved creative, budget, provider account | draft ID; launch is separately authorized |
| POST /v1/orders | SKU/service, amount, contact, idempotency key | order ID, pending payment or next action |
| POST /v1/bookings | service, slot, customer, operation key | confirmed/held/conflict according to policy |
| Inbound webhook | provider event ID, signature, timestamp, payload | verification, dedup, reconcile; never trust browser callback |

Event envelope candidate: event_id, event_type, schema_version, occurred_at UTC, workspace_id, actor/service, correlation_id, causation_id, aggregate_id, aggregate_version, minimal payload. Never store raw secrets or unnecessary biometric material in events. Outbox and inbox dedup required for externally consequential operations. API/MCP authentication, schemas, exact rate limits and error codes remain TBD.

## D.6 Release gates (proposed, no implicit scope reduction)

| Gate | Required evidence | Blocked if |
| --- | --- | --- |
| G-01 Product | All 16 MOD and 48 FR acceptance scenarios mapped and executed; flagship goods/services and F.4 | Scope deferred without founder approval |
| G-02 Creative | Real approved references; visual, product and UZ/RU language QC; costs measured | Unacceptable drift, unsupported voice, wrong claims |
| G-03 Finance | Ledger/retry/reconciliation tests; approved prices, payment/refund terms | Duplicate charge, missing agreement, unknown settlement |
| G-04 Publishing/Ads | Verified official permission, format, scheduled/partial delivery tests, spend policy | Unverified provider or invalid grant |
| G-05 Security/Privacy | Tenant isolation, threat model, consent/revocation, deletion/export, legal review | Unlawful processing or unresolved data residency |
| G-06 Commerce | End-to-end offer → permitted ad/CTA → checkout/booking; verified payment, inventory and booking concurrency | False paid status or double booking |
| G-07 Operations | Monitoring, backups/restore, support, incident procedures, pilot metrics | Unverified recovery or missing operational owner |
| G-08 Global | Single identity, locale/currency/timezone, domain routes, legal and region config | Regional legal incompatibility unresolved |

<a id="appendix-e"></a>

# Appendix E — TEZSOT Master Documentation Audit v1.0 (historical v1.1 report; current interpretation in F)

## E.1 Source disposition by exact non-overlapping ranges

Every original line (including headings, separators and terminal empty line) belongs to exactly one reviewed range below. This table is curated by semantic topic, not automatic lexical deduplication. Linked C requirements can span multiple sources; purely historical/context/evidence clauses remain explicit reference, not implied feature. Original text in A is preserved independently.

| Source (immutable commit) | Canonical destination § | Semantic disposition | Related detailed requirements |
| --- | --- | --- | --- |
| [1.md L1–12](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L1-L12) | 01,03,14 | context | I18N-452 |
| [1.md L13–26](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L13-L26) | 03–11 | superseded positioning / preserve commerce | PRD-401 |
| [1.md L27–42](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L27-L42) | 08,09 | market context | PRD-401, PRD-403 |
| [1.md L43–58](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L43-L58) | 17–19 | ICP updated by ADR-002 | PRD-401 |
| [1.md L59–72](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L59-L72) | 20 | JTBD | PRD-401 |
| [1.md L73–90](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L73-L90) | 09,10,22 | positioning rebranded | PRD-403 |
| [1.md L91–106](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L91-L106) | 25,54 | optional journey | UX-402, FR-407 |
| [1.md L107–128](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L107-L128) | 33–53,119,125 | requirements | FR-407, FR-408, BR-409, FR-410, FR-433, FR-434, BR-435, FR-436 |
| [1.md L129–143](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L129-L143) | 23,24,111–115 | hybrid replaces narrow model | BR-435, BR-438 |
| [1.md L144–154](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L144-L154) | 89,107 | integration candidates | FR-433, FR-434, INT-450 |
| [1.md L155–183](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L155-L183) | 11,62 | brand reference | PRD-405, NFR-451 |
| [1.md L184–216](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L184-L216) | 14,121 | pilot hypotheses | PRD-404, I18N-452 |
| [1.md L217–234](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L217-L234) | 53,119 | metrics | FR-436, PRD-437 |
| [1.md L235–254](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L235-L254) | 82,120,122 | historical status | PRD-406, NFR-451 |
| [1.md L255–262](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L255-L262) | 07,09,78 | communication rules | PRD-403, FR-433 |
| [1.md L263–274](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L263-L274) | 121 | pilot actions | PRD-403, PRD-404 |
| [1.md L275–290](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L275-L290) | 11,14 | legacy copy / non-normative | PRD-405 |
| [1.md L291–296](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/1.md#L291-L296) | 130 | TBD | PRD-405 |
| [2.md L1–29](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L1-L29) | 01,03,35,133 | reference/context | Context / evidence A (no new normative requirement) |
| [2.md L30–45](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L30-L45) | 17–22 | secondary use cases | FR-419 |
| [2.md L46–72](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L46-L72) | 21,54,71,77 | example / prompts | UX-402, FR-419, PRD-463 |
| [2.md L73–85](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L73-L85) | 48,86,87 | entities | FR-407, FR-416, FR-423 |
| [2.md L86–92](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L86-L92) | 42,74,78 | character input | FR-407, FR-416, FR-417, AI-418, FR-423 |
| [2.md L93–98](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L93-L98) | 33,43,77 | product refs | FR-407, AI-415, AI-418, FR-423 |
| [2.md L99–106](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L99-L106) | 48,94 | deletion semantics | FR-407, FR-423, DATA-424 |
| [2.md L107–131](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L107-L131) | 39,49,69,74 | image modes / benchmark limits | FR-410, AI-412, FR-413 |
| [2.md L132–139](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L132-L139) | 40 | video modes | FR-420 |
| [2.md L140–159](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L140-L159) | 40,69,74 | reference model matrix | FR-420, AI-421, INT-454 |
| [2.md L160–171](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L160-L171) | 41,42,77 | voice and refs | AI-418, FR-420, AI-421, FR-422 |
| [2.md L172–181](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L172-L181) | 51,59,106 | planner and schedule | FR-429, FR-430, INT-432, I18N-452 |
| [2.md L182–201](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L182-L201) | 51,52,89 | channel capability benchmark | FR-430, INT-431, INT-455 |
| [2.md L202–207](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L202-L207) | 45,123 | community candidate | FR-428 |
| [2.md L208–217](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L208-L217) | 45,111,123 | UGC Kit benchmark | FR-428, FR-459 |
| [2.md L218–234](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L218-L234) | 111–115 | plan benchmark | BR-438, BR-439, BR-456 |
| [2.md L235–245](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L235-L245) | 75,80,115 | limits and latency benchmark | BR-438, BR-439, BR-442, NFR-451, BR-456 |
| [2.md L246–259](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L246-L259) | 79,114 | reference pricing | INT-432, BR-440, BR-442, BR-457 |
| [2.md L260–275](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L260-L275) | 79,119 | cost examples | BR-440, BR-457 |
| [2.md L276–284](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L276-L284) | 76,114 | refund behavior | BR-441, BR-457 |
| [2.md L285–293](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L285-L293) | 63,88 | surfaces | FR-423, INT-443 |
| [2.md L294–309](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L294-L309) | 30,59,88 | MCP scopes and budget | FR-423, INT-443, SEC-444, INT-462 |
| [2.md L310–326](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L310-L326) | 70,88,90 | API lifecycle | FR-423, INT-443, SEC-444, AI-445, INT-462 |
| [2.md L327–334](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L327-L334) | 50,94 | licensing | SEC-446, SEC-449 |
| [2.md L335–342](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L335-L342) | 78,109 | moderation/consent | INT-432, SEC-446, SEC-447 |
| [2.md L343–359](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L343-L359) | 91,94,109 | data retention benchmark | DATA-424, INT-432, SEC-447, DATA-448, SEC-461 |
| [2.md L360–380](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L360-L380) | 77,119,128 | pilot criteria | FR-422, FR-436, PRD-437, NFR-453 |
| [2.md L381–394](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/2.md#L381-L394) | 01,132,133 | evidence limitations | PRD-464 |
| [3.md L1–11](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L1-L11) | 01,03,22 | reference/context | Context / evidence A (no new normative requirement) |
| [3.md L12–27](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L12-L27) | 17–20 | audience | PRD-401 |
| [3.md L28–37](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L28-L37) | 25,54,56 | entry/auth reference | UX-402, I18N-452 |
| [3.md L38–50](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L38-L50) | 34,54,77 | workflow | UX-402, FR-414 |
| [3.md L51–60](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L51-L60) | 39,45,71 | presets | FR-411, FR-414 |
| [3.md L61–66](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L61-L66) | 33,47,73 | catalog/brand | FR-407, FR-408, FR-414, FR-426 |
| [3.md L67–72](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L67-L72) | 36,46,59 | agent | FR-414, FR-426, FR-427, FR-429 |
| [3.md L73–78](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L73-L78) | 37,60,93 | board/grants | FR-414, FR-423, FR-425, FR-427, FR-429 |
| [3.md L79–86](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L79-L86) | 34,38–40 | formats | FR-410 |
| [3.md L87–102](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L87-L102) | 39,74 | reference input limits | FR-410, AI-412 |
| [3.md L103–125](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L103-L125) | 43,77 | category quality | AI-415 |
| [3.md L126–141](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L126-L141) | 21,43,77 | examples | PRD-463 |
| [3.md L142–152](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L142-L152) | 51,89 | integration boundaries | FR-408, INT-431, INT-450 |
| [3.md L153–171](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L153-L171) | 111–115 | pricing benchmark | BR-438, BR-439, BR-458 |
| [3.md L172–179](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L172-L179) | 79,114,119 | cost example/anomaly | BR-440, BR-441, AI-445, BR-458 |
| [3.md L180–190](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L180-L190) | 50,78,94,109 | draft terms/data | DATA-424, SEC-446, SEC-447, DATA-448, SEC-449, SEC-461 |
| [3.md L191–205](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L191-L205) | 77,119,128 | pilot | FR-436, PRD-437, NFR-453 |
| [3.md L206–217](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/3.md#L206-L217) | 01,132,133 | evidence limitations | PRD-464 |
| [4.md L1–9](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L1-L9) | 03,22,133 | reference positioning | Context / evidence A (no new normative requirement) |
| [4.md L10–21](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L10-L21) | 08,09,22 | value proposition | PRD-403 |
| [4.md L22–31](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L22-L31) | 36,37,54 | agent workflow | UX-402, FR-425, FR-427 |
| [4.md L32–42](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L32-L42) | 39,45–47,59 | presets, batch, Combine | FR-411, FR-414, FR-425, FR-427 |
| [4.md L43–48](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L43-L48) | 33,47,73 | brand | FR-414, FR-426, FR-427, INT-450 |
| [4.md L49–67](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L49-L67) | 43,77 | vertical styles | PRD-463 |
| [4.md L68–75](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L68-L75) | 17–20 | secondary audiences | Context / evidence A (no new normative requirement) |
| [4.md L76–81](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L76-L81) | 50,78,94 | qualified licensing | SEC-446, SEC-449 |
| [4.md L82–90](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L82-L90) | 111–115 | pricing reference | BR-439, BR-458 |
| [4.md L91–98](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L91-L98) | 22,133 | company history only | INT-450, PRD-460 |
| [4.md L99–117](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/4.md#L99-L117) | 09,22,132 | differentiation/evidence | PRD-464 |
| [5.md L1–16](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L1-L16) | 03,22,133 | reference positioning | PRD-460 |
| [5.md L17–27](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L17-L27) | 17–21 | secondary audiences | PRD-401 |
| [5.md L28–37](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L28-L37) | 42,77 | character locks | FR-416, AI-418 |
| [5.md L38–42](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L38-L42) | 39,49 | photo modes | Context / evidence A (no new normative requirement) |
| [5.md L43–48](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L43-L48) | 35,40,41 | video modes | FR-419, FR-420, FR-422 |
| [5.md L49–51](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L49-L51) | 33,43,48 | product refs | FR-419 |
| [5.md L52–62](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L52-L62) | 51,52 | channel conflict | FR-429, FR-430, INT-455 |
| [5.md L63–71](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L63-L71) | 88 | MCP benchmark | INT-443, INT-462 |
| [5.md L72–80](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L72-L80) | 30,79,88 | permissions | INT-443, SEC-444, INT-462 |
| [5.md L81–101](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L81-L101) | 111–115 | pricing benchmark | BR-438, BR-439, BR-441, INT-450, BR-456, BR-457 |
| [5.md L102–109](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L102-L109) | 63,69,78,94 | technology claims reference | SEC-446, NFR-451 |
| [5.md L110–116](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/5.md#L110-L116) | 21,35,59 | use cases | FR-419, PRD-463 |
| [6.md L1–12](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/6.md#L1-L12) | 03,22,133 | reference overview | PRD-460 |
| [6.md L13–25](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/6.md#L13-L25) | 08,09,25 | problem/solution | PRD-403 |
| [6.md L26–42](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/6.md#L26-L42) | 36,39,45–47 | agent/presets/batch | FR-411, FR-414, FR-427 |
| [6.md L43–51](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/6.md#L43-L51) | 33,37,54 | workflow | UX-402, FR-425, FR-426 |
| [6.md L52–74](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/6.md#L52-L74) | 43,77 | vertical taxonomy | AI-415 |
| [6.md L75–82](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/6.md#L75-L82) | 17–20 | audience | PRD-401 |
| [6.md L83–90](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/6.md#L83-L90) | 50,111–115 | billing/licensing benchmark | BR-439, SEC-449, BR-458 |
| [6.md L91–95](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/6.md#L91-L95) | 22 | differentiation | Context / evidence A (no new normative requirement) |
| [7.md L1–24](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L1-L24) | 03,06,22,133 | reference positioning | Context / evidence A (no new normative requirement) |
| [7.md L25–32](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L25-L32) | 42,74 | character | FR-416, FR-419 |
| [7.md L33–39](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L33-L39) | 39,43,114 | image/benchmark cost | FR-419 |
| [7.md L40–46](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L40-L46) | 40,69,74 | video models | FR-419, FR-420 |
| [7.md L47–60](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L47-L60) | 51,52,80,88,115 | publishing/limits | FR-419, FR-429, FR-430, INT-455 |
| [7.md L61–75](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L61-L75) | 35,54,59,88 | workflow and agent example | UX-402 |
| [7.md L76–87](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L76-L87) | 42,69,77 | technology claims | AI-418, INT-454 |
| [7.md L88–113](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L88-L113) | 111–115 | free/paid benchmarks | BR-438, BR-439, BR-441, BR-442, BR-456, BR-457 |
| [7.md L114–122](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L114-L122) | 45,123 | UGC Kit | FR-428, FR-459 |
| [7.md L123–135](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L123-L135) | 17–21,133 | audiences/third-party metrics | PRD-401 |
| [7.md L136–154](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L136-L154) | 88,89 | integrations reference | INT-443, INT-462 |
| [7.md L155–166](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L155-L166) | 133 | external company only | PRD-460 |
| [7.md L167–180](https://github.com/bozorkom21/tezsot/blob/ddfcf30ae8e8a966f6f4cc5196a8df3cef8cb4eb/docs/unsort/7.md#L167-L180) | 22,132 | differentiation/evidence | PRD-464 |

## E.2 Audit findings and corrections

| Finding | Correction | Status |
| --- | --- | --- |
| AUD-001 Broad traceability only | C registry and E.1 fine-grained source ranges with pinned links | Corrected |
| AUD-002 48 approved sub-capabilities lacked separate test scenarios | D.1 48 new unique AC linked to original FR | Corrected |
| AUD-003 Architecture boundaries not executable enough | D.2–D.5 proposed authority, service ownership, state transitions, event and API contracts | Corrected as PROPOSED; concrete schemas TBD |
| AUD-004 External pricing/model/channel limits could be misinterpreted | C reference-only rows and precise status plus release gates | Corrected |
| AUD-005 Consent and deletion rules lacked operational granularity | C consent/revocation, per-object deletion, retention and export policies | Corrected in behavior; legal parameters TBD |
| AUD-006 Cross-domain identity lacked explicit mechanism | ADR-016 proposed cross-domain authorization; no cross-TLD shared cookies | Corrected as PROPOSED |
| AUD-007 Publication and payment could duplicate after uncertain network outcome | D.4 explicit unknown/reconciliation, operation keys, per-destination retry and signed event | Corrected as PROPOSED |
| AUD-008 MVP approved vs phased delivery might be misread | G-01 release gate, all 16 and 48 included; provider gaps not silently deferred | Corrected |
| AUD-009 Booking concurrency / budget enforcement omitted detailed test | AC-818, AC-813 and D.4 state transition rules | Corrected as PROPOSED test |
| AUD-010 Marketing metrics and claim boundaries incomplete in core | C explicit pilot rubrics, metrics and honest messaging | Corrected |
| AUD-011 Prior matrix status implied independently measured unique requirements | Separate counts of source lines, detailed groups, confirmed scope and evidence; no invented dedup count | Corrected |
| AUD-012 Source links used mutable main | C/E links pinned to original consolidation commit, original evidence retained | Corrected for new audit tables |

## E.3 Task and founder decision checklist

| task.md section | Requirement | Result / evidence |
| --- | --- | --- |
| 1–5 | Role, context, sources, consolidation principles | 134 sections; approved ADRs; reference separation; exact evidence A; status taxonomy |
| 6 | Six phases: discovery, analysis, consolidation, architecture, production, QA | Source manifest, C–E semantic review, committed file and post-write verification |
| 7 | Minimum 134-section structure | All original section numbers preserved; additions are appendices |
| 8 | 24-field standard per module | §125 + D.1–D.6: module-specific behavior, inputs, outputs, actors, permissions, exceptions and tests; exact provider/API/limits TBD, not invented |
| 9 | Multi-domain / Global Ready | ADR-010; §100–110; D.2 and global gate |
| 10 | Stable requirement IDs, priorities, diagrams, Given/When/Then | §125–127, C, D; original identifiers retained; proposed tests distinguished |
| 11 | Conflict handling | §130 plus E.2; superseding decisions explicit; external uncertainty retained |
| 12 | Traceability | B + C + E.1 exact source ranges and canonical disposition; source lines mechanically checked |
| 13 | Quality standard | Evidence fidelity, normalized vocabulary, status and scope boundaries; no claim of implementation |
| 14 | Restrictions | Only docs/about.md modified; sources and code unchanged |
| 15 | Definition of Done | All structural and preservation checks; semantic review by assistant, not independent human certification; open legal/provider/price questions remain |
| 16 | Execution report | §E.4 actual counts with denominators; duplicate count not inferred |
| 17 | Execute now | Updated actual repository file, no background promise |

| ADR | Approved decision | Audit result |
| --- | --- | --- |
| 001 | AI Business Content & UGC Platform | §3,10,34; commerce secondary |
| 002 | SMB | §17–20, C; no compulsory creator-first ICP |
| 003 | Tool First | §25,55,58, AC-101; optional Brand Kit |
| 004 | 16 MVP modules | §27,120,125; D.6 G-01; no removal |
| 005 | 14 Character & UGC capabilities | FR-101–114; AC-601–614 |
| 006 | 16 Content Automation capabilities | FR-201–216; AC-701–716 |
| 007 | 18 Commerce/Advertising capabilities | FR-301–318; AC-801–818 |
| 008 | Hybrid Monetization | §23,111–115; no invented price |
| 009 | Laravel + PostgreSQL + microservices | §26,81–85; detailed boundaries proposed, not confirmed |
| 010 | Single Global Platform | §100–110, ADR-012/016 proposed; one DB/account/infra |

## E.4 Audit execution report

- Sources: 7/7, original SHA manifest unchanged; 1,415 physical line entries (terminal empty lines included). Prior evidence blocks: 84. Original text preservation verified independently of requirement grouping.
- Semantic source ranges: 108, non-overlapping and complete across all 7 files, including context/evidence lines. This is 100% **source-line disposition coverage**, not a statistically measured proof of 100% atomic semantic coverage.
- Existing canonical IDs: 87, including 64 confirmed functional IDs (16 modules + 48 sub-capabilities). New C semantic groups: 64; breakdown: CONFIRMED / MUST: 22; PROPOSED / SHOULD: 24; TBD / gate: 6; DEPRECATED / replaced: 1; REFERENCE / not normative: 11. These include proposed refinements and reference-only items, not all new mandatory features. Each group has a source and check.
- Acceptance: 48/48 approved sub-capabilities mapped individually, plus 16 module-level and 11 existing cross-cutting AC; new tests are specifications, not executed application tests. New proposed architecture ADR-011–017; original 10 founder ADR unchanged.
- Existing 18 conflict/distinction groups and 15 TBD groups retained; no external terms or current integration verified beyond the historical sources. Exact duplicate count and exact count of independently atomized unique requirements are not measured; no fabricated values. Semantic coverage assessed by curated range review, not an independent human audit.
- Release blockers requiring evidence: provider/API availability, lawful consent/retention and data-residency review, pricing/credits/fees, payment settlement, scope-specific production tests, operational SLOs. No new founder questions are required merely to maintain this draft, but unresolved production gates must be satisfied before commercial launch.
- Scope of change: docs/about.md only. Source/task/code not to be modified. No migrations, deployment, or dependencies installed.

<a id="appendix-f"></a>

# Appendix F — TEZSOT Master Documentation Consolidation v2.0 (CURRENT)

## F.1 Source precedence and manifest

Baseline [audited v1.1](https://github.com/bozorkom21/tezsot/blob/1b360eddde2d00463bbfc2c6cb523222b354151f/docs/about.md), blob 677c41dfe674c1acffc2d4511fb3f70e81b968c7. task.md blob 96f830e90d9c889c10a8e11ae4b323cb580aa6e8 and seven unchanged source files in A/E. Latest 24 explicit founder decisions and subsequent mission clarification (22.12.2026) take precedence. Marketing product.md v2.0 (§§1–16) from conversation was used because repository product.md and docs/product.md returned 404 and repository search returned no matches. Not uploaded/edited. 36 ideas/12 sample scenarios in brief, 21 promotional reels, 21 reusable UGC demos and 90-day SMM assignment are production workstreams, not proof of live features or extra fixed launch quotas. Historical evidence A and previous audit E retained; F governs superseded interpretations. No new product decisions from recommendations or visual mockups.

**Brand manifesto:** Предпринимателям нужны покупатели, заказы, бронирования и продажи, а не просмотры, лайки и AI сами по себе. Миссия — сократить путь от товара до покупателя. AI Commerce Platform, Uzbekistan First; Content → Advertising → Commerce → Analytics. One Photo. One Ad. One Link. / От фотографии до продажи / Suratdan savdogacha. Загрузи. Продвигай. Продавай. / Yukla. Reklama qil. Sot. Скорость и простота подготовки, не обещание гарантированных продаж. Услуга начинается с описания; прямые инструменты остаются самостоятельными.

| ADR | Founder selection | Decision | Current disposition | Canonical § |
| --- | --- | --- | --- | --- |
| ADR-018 | 11/E | Hybrid Creative Experience | Independent tools, studio, optional projects, personal space | 25,54,60 |
| ADR-019 | 12/all | 78-tool catalog | 78 named tools, 8 categories; no implicit MVP reduction or automatic launch quota | 27,120,F.3 |
| ADR-020 | 13/F | Navigation by UI references | Defer final navigation/IA until uploaded UI audited | 58,62 |
| ADR-021 | 14/A | One-Click Generation | Minimal input, automatic model and params, visible cost before launch | 36,54,74 |
| ADR-022 | 15/D | Template-Based Production | Ready reusable demo and personalized template output | 37,45,72 |
| ADR-023 | 16/E | Hybrid AI Gateway | Automatic routing, mapping and compatible fallback, admin cost/quality | 68,69,76 |
| ADR-024 | 17/A | Personal Workspace | Owner's personal resources, no mandatory business/team workspace | 30,32,85 |
| ADR-025 | 18/B | Folder-Based Library | User-controlled folders/projects/categories, compatible asset reuse | 48,60 |
| ADR-026 | 19/A | Apple Minimalism | Approved visual direction, exact tokens/UI deferred | 61,62,65 |
| ADR-027 | 20/E | Universal Application Ecosystem | Web, PWA, iOS, Android, Telegram Mini App and Bot; common backend/account/wallet/library | 63,81,123 |
| ADR-028 | 21/C | MCP First | External MCP priority; internal API retained; public API/SDK not priority | 88,93 |
| ADR-029 | 22/D | Universal Admin Platform | Central product, templates, gateway, finance, content, integrations, regional safety and ops admin | 116 |
| ADR-030 | 23/E | Universal Credit Economy | Free start, subscription, buy credits without subscription, topup, dynamic quotes, unified wallet | 24,111,114 |
| ADR-031 | 24/E | Adaptive Global Trust & Safety | Consent, moderation, privacy, identity, regional policies, finance/agent control, review/appeal | 78,93,94,109 |

## F.2 Decision-derived requirement and acceptance matrix

15 consolidation groups derive from approved decisions/mission; no new independent modules. FR-501–515 and AC-901–915 supplement old IDs. Specific verification cases proposed, not executed. Technical details TBD.

| Requirement | Source | Subject | Required behavior | Proposed verification | § |
| --- | --- | --- | --- | --- | --- |
| FR-501 | ADR-018 | Hybrid Creative Experience | Independent tools, studio, optional projects, personal space | AC-901: Direct creation without project/brand; result reusable in compatible tool or commercial journey | 25,54,60 |
| FR-502 | ADR-019 | 78-tool catalog | 78 named tools, 8 categories; no implicit MVP reduction or automatic launch quota | AC-902: Catalog equals approved names; all prior FR retained; release allocation separately | 27,120,F.3 |
| FR-503 | ADR-020 | Navigation by UI references | Defer final navigation/IA until uploaded UI audited | AC-903: No invented menu/route mandated before UI audit | 58,62 |
| FR-504 | ADR-021 | One-Click Generation | Minimal input, automatic model and params, visible cost before launch | AC-904: Given required input and quote, start without manual model/prompt; invalid input blocked | 36,54,74 |
| FR-505 | ADR-022 | Template-Based Production | Ready reusable demo and personalized template output | AC-905: Two different offers use same template; own identity, language and CTA; no mandatory manual storyboard | 37,45,72 |
| FR-506 | ADR-023 | Hybrid AI Gateway | Automatic routing, mapping and compatible fallback, admin cost/quality | AC-906: Unavailable provider switches only within approved compatibility/quote or stops; no duplicate charge | 68,69,76 |
| FR-507 | ADR-024 | Personal Workspace | Owner's personal resources, no mandatory business/team workspace | AC-907: New account creates without company; other owner's asset denied; owner approval works | 30,32,85 |
| FR-508 | ADR-025 | Folder-Based Library | User-controlled folders/projects/categories, compatible asset reuse | AC-908: Move asset and reuse it; version/owner intact; no required AI tags | 48,60 |
| FR-509 | ADR-026 | Apple Minimalism | Approved visual direction, exact tokens/UI deferred | AC-909: Review after UI refs; accessible states; no invented final palette | 61,62,65 |
| FR-510 | ADR-027 | Universal Application Ecosystem | Web, PWA, iOS, Android, Telegram Mini App and Bot; common backend/account/wallet/library | AC-910: Two supported clients see same authorized balance/assets; unavailable feature explained | 63,81,123 |
| FR-511 | ADR-028 | MCP First | External MCP priority; internal API retained; public API/SDK not priority | AC-911: Allowed client sees only scoped tools/assets; revoked grant or cap blocks external action | 88,93 |
| FR-512 | ADR-029 | Universal Admin Platform | Central product, templates, gateway, finance, content, integrations, regional safety and ops admin | AC-912: Authorized config change audited, unauthorized denied; historical quotes/versions unchanged | 116 |
| FR-513 | ADR-030 | Universal Credit Economy | Free start, subscription, buy credits without subscription, topup, dynamic quotes, unified wallet | AC-913: Eligible topup without subscription; same wallet; duplicate request no extra debit, failed job released, ad funds separate | 24,111,114 |
| FR-514 | ADR-031 | Adaptive Global Trust & Safety | Consent, moderation, privacy, identity, regional policies, finance/agent control, review/appeal | AC-914: Unconsented/withdrawn face or voice denied; unsafe result blocked; dispute review, scoped data | 78,93,94,109 |
| FR-515 | ADR-001 refinement; 1.md §§1,4–7,10–12; product.md v2.0 §§1–4; founder manifesto | One Photo. One Ad. One Link. | Complete goods/services flow, sales-oriented mission, independent direct tools | AC-915: verified offer, authorized creative/ad budget, CTA yields order/booking, verified events visible; direct tool alternative works | 3,9,10,43,44,54,119,120 |

## F.3 Canonical tool catalog (78 tools, 8 categories)

Exact founder-approved names/categories. IDs, module allocation and TC checks are proposed documentation mappings, not deployed endpoints or full tool specs. All applicable generation tools inherit One-Click, template compatibility, necessary inputs, quote, permissions/safety, job status, review and asset reuse. Management/read/edit tools do not require generation when inappropriate. Additional catalog-only capabilities require release allocation; all existing FR and modules retained.

| ID | Category | Approved tool | Proposed module mapping | Proposed acceptance focus |
| --- | --- | --- | --- | --- |
| TOOL-001 | AI Photography | Product Photography | MOD-001 | TC-001: product identity |
| TOOL-002 | AI Photography | Lifestyle Photography | MOD-001 | TC-002: realistic context and scale |
| TOOL-003 | AI Photography | Fashion Photography | MOD-001 | TC-003: garment cut/print |
| TOOL-004 | AI Photography | Food Photography | MOD-001 | TC-004: real portion/ingredients |
| TOOL-005 | AI Photography | Jewelry Photography | MOD-001 | TC-005: stones and engraving |
| TOOL-006 | AI Photography | Beauty Photography | MOD-001 | TC-006: shade/packaging |
| TOOL-007 | AI Photography | AI Photoshoot | MOD-001, MOD-005 | TC-007: consistent authorized subject |
| TOOL-008 | AI Photography | Product-in-Hand | MOD-001, MOD-004 | TC-008: realistic interaction |
| TOOL-009 | AI Photography | Virtual Try-On | MOD-001, MOD-002 | TC-009: authorized subject, no fit guarantee |
| TOOL-010 | AI Photography | Advertising Banner | MOD-001, MOD-006 | TC-010: verified offer and CTA |
| TOOL-011 | AI Image Editing | Background Removal | MOD-002 | TC-011: isolate subject |
| TOOL-012 | AI Image Editing | Background Replacement | MOD-002 | TC-012: preserve subject |
| TOOL-013 | AI Image Editing | Object Removal | MOD-002 | TC-013: remove selected object, preserve source |
| TOOL-014 | AI Image Editing | Object Replacement | MOD-002 | TC-014: preserve protected areas |
| TOOL-015 | AI Image Editing | Generative Fill | MOD-002 | TC-015: fill selected region |
| TOOL-016 | AI Image Editing | Image Upscaler | MOD-002 | TC-016: compatible enhanced rendition |
| TOOL-017 | AI Image Editing | Image Restoration | MOD-002 | TC-017: new restored version |
| TOOL-018 | AI Image Editing | Image Relighting | MOD-002 | TC-018: identity retained |
| TOOL-019 | AI Image Editing | Image Reframing | MOD-002 | TC-019: important label visible |
| TOOL-020 | AI Image Editing | Style Transfer | MOD-002 | TC-020: rights and identity |
| TOOL-021 | AI Image Editing | Copy Pose | MOD-002, MOD-005 | TC-021: authorized pose and subject |
| TOOL-022 | AI Image Editing | Image to Image | MOD-002 | TC-022: compatible source variant |
| TOOL-023 | AI Video Studio | Text to Video | MOD-003 | TC-023: text yields compatible clip |
| TOOL-024 | AI Video Studio | Image to Video | MOD-003 | TC-024: start-frame continuity |
| TOOL-025 | AI Video Studio | Product to Video | MOD-003, MOD-004 | TC-025: preserve SKU |
| TOOL-026 | AI Video Studio | Video to Video | MOD-003 | TC-026: new rendition |
| TOOL-027 | AI Video Studio | Motion Control | MOD-003 | TC-027: compatible motion reference |
| TOOL-028 | AI Video Studio | Product Showcase | MOD-003, MOD-004 | TC-028: truthful demonstration |
| TOOL-029 | AI Video Studio | Cinematic Commercial | MOD-003, MOD-004, MOD-010 | TC-029: continuity and CTA |
| TOOL-030 | AI Video Studio | Video Extension | MOD-003 | TC-030: boundary continuity |
| TOOL-031 | AI Video Studio | Video Upscaler | MOD-003 | TC-031: compatible enhanced clip |
| TOOL-032 | AI Video Studio | Video Reframing | MOD-003 | TC-032: important subject visible |
| TOOL-033 | AI UGC & Characters | AI Character Generator | MOD-005 | TC-033: reusable consistent character |
| TOOL-034 | AI UGC & Characters | Character Library | MOD-005 | TC-034: licensed character reference |
| TOOL-035 | AI UGC & Characters | Photo to Avatar | MOD-005 | TC-035: authorized photo |
| TOOL-036 | AI UGC & Characters | Digital Twin | MOD-005 | TC-036: verified consent/revocation |
| TOOL-037 | AI UGC & Characters | Talking Head | MOD-004, MOD-007 | TC-037: speech and lip sync |
| TOOL-038 | AI UGC & Characters | UGC Video Generator | MOD-004, MOD-010 | TC-038: personalized offer, truthful claims |
| TOOL-039 | AI UGC & Characters | AI Brand Ambassador | MOD-005, MOD-008 | TC-039: consistent reusable presenter |
| TOOL-040 | AI UGC & Characters | Multi-Character Scenes | MOD-004, MOD-005 | TC-040: distinct identities |
| TOOL-041 | AI UGC & Characters | AI Reaction Videos | MOD-004, MOD-003 | TC-041: no fake testimonials |
| TOOL-042 | AI UGC & Characters | Character Storytelling | MOD-004, MOD-005, MOD-006 | TC-042: series continuity |
| TOOL-043 | AI UGC & Characters | Virtual Influencer | MOD-005, MOD-004 | TC-043: synthetic disclosure |
| TOOL-044 | AI Voice & Audio | Text to Speech | MOD-007 | TC-044: supported voice/pronunciation |
| TOOL-045 | AI Voice & Audio | Voice Cloning | MOD-007 | TC-045: consent/revocation |
| TOOL-046 | AI Voice & Audio | Voice Library | MOD-007 | TC-046: licensed voice and locale |
| TOOL-047 | AI Voice & Audio | Lip Sync | MOD-007, MOD-003 | TC-047: audio alignment |
| TOOL-048 | AI Voice & Audio | AI Dubbing | MOD-007 | TC-048: meaning preserved |
| TOOL-049 | AI Voice & Audio | Audio Enhancement | MOD-007 | TC-049: speech preserved |
| TOOL-050 | AI Voice & Audio | Speech to Text | MOD-007, MOD-006 | TC-050: correctable transcript |
| TOOL-051 | AI Voice & Audio | AI Sound Effects | MOD-007 | TC-051: compatible format and rights |
| TOOL-052 | AI Writing & Storytelling | Content Ideas | MOD-006, MOD-013 | TC-052: relevant ideas |
| TOOL-053 | AI Writing & Storytelling | Script Generator | MOD-006 | TC-053: verified script facts |
| TOOL-054 | AI Writing & Storytelling | Storyboard Generator | MOD-006, MOD-003 | TC-054: ordered shots/timing |
| TOOL-055 | AI Writing & Storytelling | Advertising Copy | MOD-006 | TC-055: truthful copy/CTA |
| TOOL-056 | AI Writing & Storytelling | Social Media Captions | MOD-006, MOD-011 | TC-056: channel constraints |
| TOOL-057 | AI Writing & Storytelling | Hook Generator | MOD-006 | TC-057: no false claim |
| TOOL-058 | AI Writing & Storytelling | Product Description | MOD-006, MOD-015 | TC-058: verified properties |
| TOOL-059 | AI Writing & Storytelling | Content Localization | MOD-006, MOD-011 | TC-059: meaning/UZ QA |
| TOOL-060 | AI Writing & Storytelling | AI Prompt Builder | MOD-006, MOD-013 | TC-060: no policy or secret override |
| TOOL-061 | AI Marketing | Brand Kit Generator | MOD-008 | TC-061: editable optional brand |
| TOOL-062 | AI Marketing | Content Strategy | MOD-013, MOD-011 | TC-062: goal and assumptions |
| TOOL-063 | AI Marketing | Content Calendar | MOD-011 | TC-063: timezone and draft status |
| TOOL-064 | AI Marketing | Campaign Builder | MOD-013, MOD-014 | TC-064: draft, no unapproved spend |
| TOOL-065 | AI Marketing | Creative A/B Testing | MOD-014, MOD-016 | TC-065: comparable goals, no causal overclaim |
| TOOL-066 | AI Marketing | Social Publishing | MOD-012 | TC-066: permission and per-channel status |
| TOOL-067 | AI Marketing | AI Ads Manager | MOD-014 | TC-067: authorized linked offer/budget |
| TOOL-068 | AI Marketing | AI Creative Agent | MOD-013 | TC-068: scoped suggested actions |
| TOOL-069 | AI Marketing | Content Analytics | MOD-016 | TC-069: verified events, unknown not zero |
| TOOL-070 | AI Commerce | Smart Product Import | MOD-015 | TC-070: verified draft, no invented data |
| TOOL-071 | AI Commerce | AI Product Editor | MOD-015 | TC-071: approved version/price |
| TOOL-072 | AI Commerce | AI Landing Page Builder | MOD-015 | TC-072: mobile offer and CTA link |
| TOOL-073 | AI Commerce | Business Storefront | MOD-015 | TC-073: approved listings, no required company |
| TOOL-074 | AI Commerce | Smart Checkout | MOD-015 | TC-074: valid order and separate payment |
| TOOL-075 | AI Commerce | Order Management | MOD-015 | TC-075: verified status |
| TOOL-076 | AI Commerce | Lead Management | MOD-015 | TC-076: deduplicated lead |
| TOOL-077 | AI Commerce | Service Booking | MOD-015 | TC-077: available slot/no overbooking |
| TOOL-078 | AI Commerce | Sales Analytics | MOD-016, MOD-015 | TC-078: verified orders/spend, attribution bounds |

Counts: AI Photography 10; AI Image Editing 12; AI Video Studio 10; AI UGC & Characters 11; AI Voice & Audio 8; AI Writing & Storytelling 9; AI Marketing 9; AI Commerce 9 = 78. No claim all are live or separate applications.

## F.4 End-to-end and negative acceptance

| ID | Trace | Given | When | Then |
| --- | --- | --- | --- | --- |
| AC-916 | FR-515, FR-301–318 | Product photo, verified price and stock | Generate template UGC, approve offer/link/ad, buyer CTA | One order for correct offer; paid only after verified matching payment event; source if available |
| AC-917 | FR-515, FR-318 | Service description, availability, no photo | Generate UGC, promote, buyer selects slot | Booking/lead visible in owner space; no SKU; conflicting reservation blocked |
| AC-918 | FR-304–306, FR-515 | No native checkout capability | Buyer presses CTA | Mobile TEZSOT offer/checkout opens; no false native claim |
| AC-919 | FR-310–315 | Ad permission or budget missing/revoked | Launch/optimize | Blocked; no external spend; recheck at dispatch |
| AC-920 | FR-307–308,318 | Duplicate callback or simultaneous booking | Retry or concurrent events | One business effect, no false paid or double booking; unknown reconciled |
| AC-921 | FR-314,316,317 | Multiple creatives share offer; partial data | Open report | Ad/CTA/lead/order/booking/verified paid distinct, missing unknown, no invented ROAS |
| AC-922 | FR-504,505,515 | Valid standalone photo/template, no commerce context | Generate photo | No forced catalog, brand, ad or project; save/export |
| AC-923 | FR-506,513,514 | Outage; fallback violates quote, locale or consent | Attempt fallback | Stop or requote/authorize; no hidden debit or policy bypass |
| AC-924 | FR-507,508,511 | MCP client grant revoked | Read/reuse/publish personal asset | Denied without leakage/spend; owner access retained |
| AC-925 | FR-515, PRD-403 | Marketing demo shows future integrations or fictional results | Review before publication | Clearly mark demo; remove fake orders/testimonials, guarantee and partnership claims |

G-01/G-04/G-06 acceptance must include goods and services full journeys; generation-only tests cannot pass commercial MVP. If required integration unavailable, mark blocked and escalate; no silent scope reduction. Tests not executed.

## F.5 Supersession and conflicts

| Previous interpretation | Current decision | Preserved boundary |
| --- | --- | --- |
| Content-first; commerce auxiliary | ADR-001 refined: AI Commerce Platform | Content & UGC functional core; complete commerce loop central, direct tools independent |
| Sequential setup required | Tool First | Only necessary inputs and authorization |
| Advanced/manual generation defaults | ADR-021 | Editable inputs/results retained |
| Mandatory per-stage production | ADR-022 templates | Internal storyboard/production/QC and final review |
| Company/team/agency default | ADR-024 personal | FR-210 owner approves specific version; agents scoped; teams future candidate |
| Smart library default | ADR-025 folders | Versions, sources and reuse |
| Mock navigation | ADR-020 defer | Real UI audit prerequisite |
| Apple Minimalism proposed | ADR-026 approved | Exact palette/tokens/Onest/motion TBD |
| Apps only future candidates | ADR-027 six target surfaces | No invented launch timing |
| Optional MCP/public API first | ADR-028 MCP First | Internal API retained; no public SDK commitment |
| Manual/single provider | ADR-023 Gateway | Compatibility, cost, rights; providers TBD |
| Basic admin | ADR-029 universal | RBAC and exact screens TBD |
| Subscription-only or benchmark rates | ADR-030 | Commission/enterprise preserved; separate ad spend |
| Provider-only moderation | ADR-031 | Own consent, regional policy, privacy and appeal |
| Content activation primary KPI | Sales-oriented | Exact commercial event definition TBD; content proxies retained |
| Literally one photo/ad/link | Simplicity metaphor | Description-only service, variants/channels supported |
| Native checkout all platforms | Capability-dependent | Universal CTA → TEZSOT offer page; native only verified |
| Personal Workspace removes review | Not allowed | FR-210 preserved via owner review |
| Tool catalog replaces FRs | Not allowed | 16 modules + 48 FR unchanged |

## F.6 Consolidation verification scope and gates

24 approved decisions (10 original + 14 additional); 7 proposed ADRs unchanged in status. 16 module cards, 48 approved subfunctions and old acceptance/traceability retained. 15 consolidated FR groups, 25 decision/flagship AC checks, 78 proposed TC checks. Source evidence A retained verbatim; previous version and historic E accessible; audit counts from v1.1 not v2.0. No product implementation, integration readiness, legal compliance, price or release date certified. No code/schema/deployment changes. Remaining: actual UI upload/audit; tool functional specs/release assignment; navigation/design tokens; providers and language QA; ads/payment permission/contracts; legal/residency; credit terms; KPI events; surface/MCP sequencing and engineering blueprint. No unapproved decisions on these items.
