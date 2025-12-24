# WhatsApp Bot с Meta Commerce Catalog (Gupshup)

## 1. Обзор

Данный проект представляет собой WhatsApp-бота, интегрированного с Meta Commerce Catalog через платформу Gupshup.  
Бот принимает события выбора товаров пользователем из каталога и обрабатывает их на backend.

**Назначение документа:**  
Описание архитектуры, webhook-интеграции, структуры payload и процесса отправки сообщений через Gupshup API.

---

## 2. Архитектура

### Компоненты

- **WhatsApp (Meta)** - клиентское приложение пользователя
- **Meta Commerce Catalog** - хранение и управление товарами
- **Gupshup** - посредник между WhatsApp и backend
- **Backend (Node.js / Express)** - бизнес-логика бота

### Поток данных

```text
Пользователь (WhatsApp)
   ↓
Meta WhatsApp
   ↓
Gupshup
   ↓ webhook
Backend (Express)
   ↓ API
Gupshup Messages API
   ↓
Пользователь
```

## Gupshup - https://apps.gupshup.io/whatsapp 

### Переменные окружения 

```text
GUPSHUP_MSG_URL=https://api.gupshup.io/wa/api/v1/msg
GUPSHUP_API_KEY=
GUPSHUP_SOURCE=
GUPSHUP_BOT_NAME=
```

- GUPSHUP_API_KEY -> Dashboard/{your_app}/Sandbox/Request - apikey
- GUPSHUP_SOURCE -> Dashboard/{your_app}/Account - Phone Number
- GUPSHUP_BOT_NAME -> Dashboard/{your_app}/Account - Display Name
- Документация -> https://docs.gupshup.io/reference/msg

### Webhook 
```js
router.post('/webhook/gupshup', (req, res) => {
	res.status(200).end() // Ответ 200 OK должен быть отправлен сразу, иначе Gupshup ретраит запрос.
	const { payload } = req.body
	console.log(`Gupshup Webhook payload:`, payload)
	console.log(`Gupshup Webhook catalog:`, payload.context?.catalog)
	console.log(`Gupshup Webhook items:`, payload.context?.catalog.order.items)
})
```

### Подключить webhook в gupshup
- Не отключать default_callback
---
- Webhook Name - Тэг
- Callback URL - перед добавлением вебхука запустить бэкенд https (можно использовать ngrok и настроить кастомный домен)
- Payload Format - Gupshup format (v2)
- Message Events - Выбрать все для тестирования (можно отсеивать в коде)
- System Events - Выбрать все

### Response payload
```bash
Gupshup Webhook payload: {
  id: '',
  source: '',
  type: 'order',
  payload: { text: '' },
  sender: {
    phone: '',
    name: '',
    country_code: '996',
    dial_code: ''
  },
  context: {
    catalog: { id: '', order: [Object] },
    forwarded: false,
    frequently_forwarded: false
  }
}
Gupshup Webhook catalog: {
  id: '',
  order: { items: [ [Object], [Object], [Object] ] }
}
Gupshup Webhook items: [
  {
    id: 'margarita_40',
    currency: 'KGS',
    amount: '1100',
    quantity: '2'
  },
  { id: 'margarita_30', currency: 'KGS', amount: '720', quantity: '2' },
  { id: '4cheese_30', currency: 'KGS', amount: '970', quantity: '1' }
]
```

### Send message
```js
export const sendMsg = async (
	destination: string, // payload.sender.phone
	message: string, // const message = "любое сообщение"
) => {
	console.log(
		`Gupshup ответ клиенту "${JSON.parse(message).text}"`
	)

	const data = {
		channel: 'whatsapp',
		source: env.gupshup.source,
		destination,
		message,
		'src.name': env.gupshup.botName,
	}

	try {
		return await axios.post(env.gupshup.msgUrl, data, {
			headers: {
				'Content-Type': 'application/x-www-form-urlencoded',
				apikey: env.gupshup.apiKey,
			},
		})
	} catch (error) {
		return console.error(
			`Gupshup ошибка при ответе клиенту\n`,
			(error as Error).message
		)
	}
}
```

### Send catalog
```js
export const sendCatalog = async (
	destination: string,
	message: string,
) => {
	console.log(`Gupshup отправка каталога клиенту`)

	const msg: CatalogMessageBody = {
		type: 'product_details',
		subType: 'catalog_message',
		body: { message },
		thumbnailId: env.meta.catalogThumbnailId, // показано в разделе Meta catalog
	}

	const data = new URLSearchParams({
		channel: 'whatsapp',
		source: env.gupshup.source,
		destination,
		message: JSON.stringify(msg),
		'src.name': env.gupshup.botName,
		disablePreview: 'true',
	})

	return axios.post(env.gupshup.msgUrl, data, {
		headers: {
			'Content-Type': 'application/x-www-form-urlencoded',
			apikey: env.gupshup.apiKey,
		},
	})
}
```


### Meta - https://www.facebook.com/commerce/

### Заполнить каталог с помощью фида xlsx 
- Пример - https://1drv.ms/x/c/a160e5ea0e6a5079/IQAITeIBKCJdRrHrsDHpuIiLAZsdGnxOQ1RbqrVA_nPRcIQ?e=WDJlMg
- META_CATALOG_THUMBNAIL_ID -> айди товара

### Переменные окружения 
```text
META_URL=https://graph.facebook.com/v24.0
META_SYSTEM_TOKEN=
META_CATALOG_ID=
META_CATALOG_THUMBNAIL_ID=
```

### Получение каталога напрямую через Meta 
- META_SYSTEM_TOKEN -> https://business.facebook.com/ - настройки компании - Пользователи/Системные пользователи - Сгенерировать маркер и предоставить управление каталогом
- Документация - https://developers.facebook.com/docs/marketing-api/catalog/guides

#### GET запрос
```bash
https://graph.facebook.com/v24.0/{{META_CATALOG_ID}}/products?fields=id,retailer_id,name,price,availability&access_token={{META_SYSTEM_TOKEN}}
```