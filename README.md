const { Telegraf, Markup, Scenes, session } = require('telegraf');

// Токен вашего бота
const BOT_TOKEN = '8989874175:AAEL1OUMt1S-B1391an5PmapomT2SqOmoHI'; 
const ADMIN_ID = 123456789; // Замените на ваш Telegram ID (куда будут приходить чеки)

const bot = new Telegraf(BOT_TOKEN);

// Условие: 50 звезд = 15 000 сум -> значит 1 звезда = 300 сум
const PRICE_PER_STAR = 300; 

// Сцена для ввода своего количества звезд
const customAmountScene = new Scenes.BaseScene('custom_amount_scene');

customAmountScene.enter(async (ctx) => {
    await ctx.editMessageText(
        '✍️ **Введите желаемое количество звезд** (просто отправьте число в чат, например: `75`):',
        {
            parse_mode: 'Markdown',
            ...Markup.inlineKeyboard([[Markup.button.callback('« Назад', 'main_menu')]])
        }
    );
});

customAmountScene.on('text', async (ctx) => {
    const text = ctx.message.text.trim();
    const count = parseInt(text, 10);

    if (isNaN(count) || count <= 0) {
        return ctx.reply('⚠️ Пожалуйста, введите корректное целое число больше 0.');
    }

    if (count > 10000) {
        return ctx.reply('⚠️ Слишком большое количество. Максимум за раз: 10000.');
    }

    // Рассчитываем сумму + добавляем уникальный хвост (от 10 до 99 сум) для идентификации платежа
    const basePrice = count * PRICE_PER_STAR;
    const uniqueTail = Math.floor(Math.random() * 90) + 10; 
    const finalPrice = basePrice + uniqueTail;

    ctx.scene.state.itemData = {
        name: `${count} Telegram Stars`,
        price: `${finalPrice.toLocaleString()} сум`,
        rawPrice: finalPrice
    };

    await ctx.scene.leave();
    return showPaymentDetails(ctx);
});

const stage = new Scenes.Stage([customAmountScene]);
bot.use(session());
bot.use(stage.middleware());

// --- МЕНЮ ---

function startMenu(ctx, isEdit = false) {
    const text = '⭐ **Магазин Telegram Stars**\n\nВыберите готовый пакет или укажите свое количество:';
    const keyboard = Markup.inlineKeyboard([
        [
            Markup.button.callback('50 звезд (15 000 сум)', 'star_50'),
            Markup.button.callback('100 звезд (30 000 сум)', 'star_100')
        ],
        [
            Markup.button.callback('200 звезд (60 000 сум)', 'star_200'),
            Markup.button.callback('500 звезд (150 000 сум)', 'star_500')
        ],
        [
            Markup.button.callback('✏️ Другое количество (своё)', 'custom_stars')
        ]
    ]);

    if (isEdit) {
        return ctx.editMessageText(text, { parse_mode: 'Markdown', ...keyboard });
    }
    return ctx.reply(text, { parse_mode: 'Markdown', ...keyboard });
}

bot.start((ctx) => startMenu(ctx, false));
bot.action('main_menu', async (ctx) => {
    await ctx.scene.leave();
    return startMenu(ctx, true);
});

// Обработка фиксированных кнопок
bot.action(/star_(\d+)/, async (ctx) => {
    const count = parseInt(ctx.match[1], 10);
    
    // Считаем сумму + уникальный хвост
    const basePrice = count * PRICE_PER_STAR;
    const uniqueTail = Math.floor(Math.random() * 90) + 10;
    const finalPrice = basePrice + uniqueTail;

    ctx.session.itemData = {
        name: `${count} Telegram Stars`,
        price: `${finalPrice.toLocaleString()} сум`,
        rawPrice: finalPrice
    };

    return showPaymentDetails(ctx);
});

bot.action('custom_stars', async (ctx) => {
    return ctx.scene.enter('custom_amount_scene');
});

// Функция вывода реквизитов и ожидания скрина
async function showPaymentDetails(ctx) {
    const item = ctx.session.itemData;

    const text = 
        `📦 Товар: **${item.name}**\n` +
        `💰 К оплате точная сумма: \`${item.price}\`\n\n` +
        `⚠️ **Важно:** Переводите **в точь-в-точь** указанную сумму (с учетом хвоста), чтобы система распознала ваш платеж!\n\n` +
        `💳 **Реквизиты для оплаты (Uzcard / Humo):**\n` +
        `• Uzcard: \`9860246602207275\`\n` +
        `• Humo: \`5614682111995470\`\n\n` +
        `📌 После оплаты **отправьте скриншот чека (картинкой)** в этот чат и ожидайте ответа от админа с одобрением оплаты.`;

    const keyboard = Markup.inlineKeyboard([
        [Markup.button.callback('❌ Отменить', 'main_menu')]
    ]);

    try {
        await ctx.editMessageText(text, { parse_mode: 'Markdown', ...keyboard });
    } catch (e) {
        await ctx.reply(text, { parse_mode: 'Markdown', ...keyboard });
    }
}

// Получение скриншота оплаты
bot.on('photo', async (ctx) => {
    if (!ctx.session || !ctx.session.itemData) {
        return ctx.reply('Сначала выберите товар через /start');
    }

    const item = ctx.session.itemData;
    const user = ctx.from;
    const username = user.username ? `@${user.username}` : `ID: ${user.id}`;
    const photoId = ctx.message.photo[ctx.message.photo.length - 1].file_id;

    const adminText = 
        `🔔 **Новый чек на проверку!**\n\n` +
        `👤 Клиент: ${username} (ID: \`${user.id}\`)\n` +
        `📦 Товар: **${item.name}**\n` +
        `💵 Сумма с хвостом: **${item.price}**`;

    await ctx.telegram.sendPhoto(ADMIN_ID, photoId, {
        caption: adminText,
        parse_mode: 'Markdown',
        ...Markup.inlineKeyboard([
            [
                Markup.button.callback('✅ Подтвердить', `approve_${user.id}`),
                Markup.button.callback('❌ Отклонить', `reject_${user.id}`)
            ]
        ])
    });

    await ctx.reply(
        '⏳ **Скриншот успешно отправлен!**\n\n' +
        'Пожалуйста, **жди ответа от админа** — как только оплата будет проверена и одобрена, звезды поступят на твой аккаунт.',
        { parse_mode: 'Markdown', ...Markup.inlineKeyboard([[Markup.button.callback('🏠 В меню', 'main_menu')]]) }
    );

    delete ctx.session.itemData;
});

// Если прислали текст вместо скрина во время ожидания
bot.on('message', async (ctx) => {
    if (ctx.session && ctx.session.itemData) {
        await ctx.reply('⚠️ Пожалуйста, отправьте именно **скриншот (картинку)** чека подтверждения оплаты.');
    }
});

// Админ-панель (Одобрить / Отклонить)
bot.action(/approve_(\d+)/, async (ctx) => {
    if (ctx.from.id !== ADMIN_ID) return ctx.answerCbQuery('Нет прав', { show_alert: true });
    const targetUserId = ctx.match[1];

    try {
        await ctx.telegram.sendMessage(targetUserId, '🎉 **Оплата одобрена администратором!** Звезды зачисляются на ваш аккаунт. Спасибо!', { parse_mode: 'Markdown' });
    } catch (e) {}

    await ctx.editMessageCaption(`${ctx.callbackQuery.message.caption}\n\n✅ **СТАТУС: ОПЛАТА ПОДТВЕРЖДЕНА**`, { parse_mode: 'Markdown' });
    await ctx.answerCbQuery('Успешно одобрено!');
});

bot.action(/reject_(\d+)/, async (ctx) => {
    if (ctx.from.id !== ADMIN_ID) return ctx.answerCbQuery('Нет прав', { show_alert: true });
    const targetUserId = ctx.match[1];

    try {
        await ctx.telegram.sendMessage(targetUserId, '❌ **Платеж отклонен администратором.** Сумма не поступила или скриншот неверный.', { parse_mode: 'Markdown' });
    } catch (e) {}

    await ctx.editMessageCaption(`${ctx.callbackQuery.message.caption}\n\n❌ **СТАТУС: ОТКЛОНЕНО**`, { parse_mode: 'Markdown' });
    await ctx.answerCbQuery('Заказ отклонен.');
});

bot.launch().then(() => console.log('Бот запущен!'));
process.once('SIGINT', () => bot.stop('SIGINT'));
process.once('SIGTERM', () => bot.stop('SIGTERM'));
