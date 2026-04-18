# Morze Signaling Server API

## Подключение

WebSocket-соединение с сервером:

```
ws://<host>:<port>
```

Порт по умолчанию: `9001`. Все сообщения — JSON-объекты, отправляемые как текстовые WebSocket-фреймы.

## Конфигурация сервера

| Параметр | CLI аргумент | Переменная окружения | По умолчанию |
|----------|-------------|---------------------|-------------|
| Порт | `argv[1]` | `PORT` | `9001` |
| Потоки | `argv[2]` | `THREADS` | `1` |
| Путь к БД | `argv[3]` | `DB_PATH` | `morze.db` |

---

## Типы комнат

| Тип | Значение | Описание |
|-----|----------|----------|
| Личная | `"direct"` | P2P-чат, максимум 2 участника. Только сигналинг (offer/answer/ICE). Сообщения идут напрямую между клиентами через WebRTC. |
| Групповая | `"group"` | Групповой чат. Сервер ретранслирует сообщения через broadcast. Поддерживает буферизацию сообщений для офлайн-участников. |

---

## Сообщения от клиента к серверу

### `join`

Вход в комнату или переподключение.

```json
{
  "type": "join",
  "roomId": "my-room",
  "username": "alice",
  "roomType": "direct"
}
```

| Поле | Тип | Обязательное | Описание |
|------|-----|-------------|----------|
| `type` | string | да | `"join"` |
| `roomId` | string | да | Идентификатор комнаты (непустая строка) |
| `username` | string | да | Имя пользователя (непустая строка) |
| `roomType` | string | нет | `"direct"` или `"group"`. По умолчанию: `"direct"`. Игнорируется, если комната уже существует. |

**Переподключение:** Если участник с таким же `username` существует в комнате, но находится офлайн (отключился без `leave`), сервер переподключает его с **тем же `peerId`**. Для групповых комнат после ответа `joined` доставляются буферизованные сообщения.

**Ошибки:**
- `"roomId and username must be non-empty"`
- `"session already joined"`
- `"room type mismatch"` — комната существует с другим типом
- `"username already in use in this room"` — такой username уже онлайн
- `"direct room supports at most 2 participants"`
- `"roomType must be 'direct' or 'group'"`

---

### `offer`

Отправка WebRTC offer другому участнику. **Только для личных комнат.**

```json
{
  "type": "offer",
  "roomId": "my-room",
  "toPeerId": "peer2",
  "sdp": { "type": "offer", "sdp": "v=0..." }
}
```

| Поле | Тип | Обязательное | Описание |
|------|-----|-------------|----------|
| `type` | string | да | `"offer"` |
| `roomId` | string | да | Идентификатор комнаты |
| `toPeerId` | string | да | ID целевого участника |
| `sdp` | any | да | SDP-данные (пересылаются как есть) |

**Ошибки:**
- `"join room before signaling"`
- `"roomId does not match active session room"`
- `"offer/answer/ice-candidate are allowed only in direct rooms"`
- `"target peer is offline"`

---

### `answer`

Отправка WebRTC answer другому участнику. **Только для личных комнат.**

```json
{
  "type": "answer",
  "roomId": "my-room",
  "toPeerId": "peer1",
  "sdp": { "type": "answer", "sdp": "v=0..." }
}
```

Поля аналогичны `offer`. Те же ошибки.

---

### `ice-candidate`

Отправка ICE-кандидата другому участнику. **Только для личных комнат.**

```json
{
  "type": "ice-candidate",
  "roomId": "my-room",
  "toPeerId": "peer1",
  "candidate": { "candidate": "candidate:...", "sdpMid": "0" }
}
```

| Поле | Тип | Обязательное | Описание |
|------|-----|-------------|----------|
| `type` | string | да | `"ice-candidate"` |
| `roomId` | string | да | Идентификатор комнаты |
| `toPeerId` | string | да | ID целевого участника |
| `candidate` | any | да | ICE-кандидат (пересылается как есть) |

Те же ошибки, что и у `offer`.

---

### `group-message`

Отправка сообщения всем онлайн-участникам группового чата. **Только для групповых комнат.**

```json
{
  "type": "group-message",
  "roomId": "my-group",
  "payload": { "text": "Привет всем!" }
}
```

| Поле | Тип | Обязательное | Описание |
|------|-----|-------------|----------|
| `type` | string | да | `"group-message"` |
| `roomId` | string | да | Идентификатор комнаты |
| `payload` | any | да | Содержимое сообщения (пересылается как есть) |

Сообщение сохраняется в базе данных сервера и рассылается всем онлайн-участникам. Офлайн-участники получат его как буферизованное сообщение при переподключении.

**Ошибки:**
- `"group-message requires fields: roomId, payload"`
- `"join room before signaling"`
- `"roomId does not match active session room"`
- `"group message allowed only in group chats"`

---

### `ack`

Подтверждение получения групповых сообщений до указанного порядкового номера.

```json
{
  "type": "ack",
  "roomId": "my-group",
  "upToSeq": 42
}
```

| Поле | Тип | Обязательное | Описание |
|------|-----|-------------|----------|
| `type` | string | да | `"ack"` |
| `roomId` | string | да | Идентификатор комнаты |
| `upToSeq` | int64 | да | Подтвердить все сообщения с `messageSeq <= upToSeq` |

Сервер обновляет курсор участника и удаляет сообщения, которые подтверждены всеми участниками комнаты. Без ACK сообщения остаются в базе данных и будут повторно доставлены при каждом переподключении.

**Ошибки:**
- `"ack requires fields: roomId, upToSeq(int)"`
- `"session is not in any room"`
- `"roomId does not match active session room"`

---

### `leave`

Явный выход из комнаты. Полностью удаляет участника.

```json
{
  "type": "leave",
  "roomId": "my-room",
  "peerId": "peer1"
}
```

| Поле | Тип | Обязательное | Описание |
|------|-----|-------------|----------|
| `type` | string | да | `"leave"` |
| `roomId` | string | да | Идентификатор комнаты |
| `peerId` | string | да | Ваш peer ID (из ответа `joined`) |

Участник полностью удаляется из комнаты и базы данных. Если участников не осталось, комната удаляется. Явного ответа об успехе нет — остальные участники получают `peer-left`.

**Ошибки:**
- `"leave requires fields: roomId, peerId"`
- `"session is not in any room"`
- `"roomId does not match active session room"`
- `"peerId does not match active session peerId"`

---

## Сообщения от сервера к клиенту

### `joined`

Ответ на успешный `join`.

```json
{
  "type": "joined",
  "roomId": "my-room",
  "roomType": "direct",
  "peerId": "peer1",
  "participants": [
    { "peerId": "peer2", "username": "bob" }
  ]
}
```

| Поле | Тип | Описание |
|------|-----|----------|
| `type` | string | `"joined"` |
| `roomId` | string | Идентификатор комнаты |
| `roomType` | string | `"direct"` или `"group"` |
| `peerId` | string | Назначенный вам peer ID (сохраните его!) |
| `participants` | array | Текущие **онлайн**-участники (кроме вас) |

**Важно:** `peerId` стабилен при переподключениях. Если вы отключитесь и снова войдёте с тем же `username`, вы получите тот же `peerId`. Сохраняйте `peerId` локально.

---

### `peer-joined`

Рассылка при входе или переподключении другого участника.

```json
{
  "type": "peer-joined",
  "roomId": "my-room",
  "peerId": "peer2",
  "username": "bob"
}
```

---

### `peer-left`

Рассылка при выходе или отключении участника.

```json
{
  "type": "peer-left",
  "roomId": "my-room",
  "peerId": "peer2"
}
```

**Примечание:** `peer-left` отправляется как при явном `leave`, так и при обрыве соединения. При обрыве соединения участник остаётся в комнате (может переподключиться). При явном `leave` участник удаляется окончательно.

---

### `offer` (пересылка)

Пересланный offer от другого участника в личной комнате.

```json
{
  "type": "offer",
  "roomId": "my-room",
  "fromPeerId": "peer1",
  "toPeerId": "peer2",
  "sdp": { "type": "offer", "sdp": "v=0..." }
}
```

---

### `answer` (пересылка)

Пересланный answer от другого участника в личной комнате.

```json
{
  "type": "answer",
  "roomId": "my-room",
  "fromPeerId": "peer2",
  "toPeerId": "peer1",
  "sdp": { "type": "answer", "sdp": "v=0..." }
}
```

---

### `ice-candidate` (пересылка)

Пересланный ICE-кандидат от другого участника в личной комнате.

```json
{
  "type": "ice-candidate",
  "roomId": "my-room",
  "fromPeerId": "peer1",
  "toPeerId": "peer2",
  "candidate": { "candidate": "candidate:...", "sdpMid": "0" }
}
```

---

### `group-message` (рассылка)

Сообщение от другого участника в групповой комнате.

```json
{
  "type": "group-message",
  "roomId": "my-group",
  "fromPeerId": "peer1",
  "messageSeq": 42,
  "payload": { "text": "Привет всем!" }
}
```

| Поле | Тип | Описание |
|------|-----|----------|
| `type` | string | `"group-message"` |
| `roomId` | string | Идентификатор комнаты |
| `fromPeerId` | string | Peer ID отправителя |
| `messageSeq` | int64 | Монотонно возрастающий порядковый номер |
| `payload` | any | Содержимое сообщения |

**Клиент должен:** отслеживать максимальный полученный `messageSeq` и отправлять `ack` периодически или после обработки.

---

### `buffered-messages`

Доставляется после `joined`, если есть неподтверждённые сообщения для данного участника. **Только для групповых комнат.**

```json
{
  "type": "buffered-messages",
  "roomId": "my-group",
  "messages": [
    {
      "messageSeq": 40,
      "fromPeerId": "peer1",
      "payload": { "text": "Вы пропустили это" },
      "createdAt": "2026-04-18T12:00:00Z"
    },
    {
      "messageSeq": 41,
      "fromPeerId": "peer2",
      "payload": { "text": "И это тоже" },
      "createdAt": "2026-04-18T12:01:00Z"
    }
  ]
}
```

Сообщения упорядочены по `messageSeq` по возрастанию. После обработки отправьте `ack` с максимальным `messageSeq`.

---

### `ack-confirm`

Ответ на успешный `ack`.

```json
{
  "type": "ack-confirm",
  "roomId": "my-group",
  "upToSeq": 42
}
```

---

### `error`

Отправляется при любой ошибке валидации или операции.

```json
{
  "type": "error",
  "message": "описание проблемы"
}
```

---

## Сценарии использования

### Личный чат (P2P)

```
Клиент A                    Сервер                    Клиент B
   |                          |                          |
   |--- join(room, alice) --->|                          |
   |<-- joined(peerId=p1) ---|                          |
   |                          |                          |
   |                          |<--- join(room, bob) -----|
   |                          |--- joined(peerId=p2) --->|
   |<-- peer-joined(p2) -----|                          |
   |                          |                          |
   |--- offer(to=p2, sdp) -->|--- offer(from=p1) ------>|
   |                          |                          |
   |                          |<-- answer(to=p1, sdp) ---|
   |<-- answer(from=p2) -----|                          |
   |                          |                          |
   |--- ice(to=p2) --------->|--- ice(from=p1) -------->|
   |<-- ice(from=p2) --------|<-- ice(to=p1) -----------|
   |                          |                          |
   |====== WebRTC P2P установлен, данные идут напрямую ===|
   |<=============== прямой data channel ===============>|
```

После установки WebRTC сообщения идут напрямую между клиентами. Сервер не участвует.

### Групповой чат с буферизацией

```
Алиса                       Сервер                    Боб (онлайн)    Кэрол (офлайн)
  |                           |                          |                  |
  |--- group-message -------->|                          |                  |
  |                           |-- сохранить в БД (seq=1)-|                  |
  |                           |--- group-message(seq=1)->|                  |
  |                           |                          |                  X
  |--- group-message -------->|                          |                  |
  |                           |-- сохранить в БД (seq=2)-|                  |
  |                           |--- group-message(seq=2)->|                  |
  |                           |                          |                  |
  |                           |<--- ack(upToSeq=2) ------|                  |
  |                           |--- ack-confirm --------->|                  |
  |                           |                          |                  |
  |                           | ... проходит время ... Кэрол переподключается
  |                           |                          |                  |
  |                           |<-------------- join(carol) -----------------|
  |                           |-------------- joined -------------------->|
  |                           |--- buffered-messages(seq=1,2) ----------->|
  |<-- peer-joined(carol) ---|--- peer-joined(carol) -->|                  |
  |                           |                          |                  |
  |                           |<-------------- ack(upToSeq=2) -------------|
  |                           |-------------- ack-confirm ---------------->|
  |                           |                          |                  |
  |                           |  (все подтвердили ->     |                  |
  |                           |   очистка сообщений)     |                  |
```

### Переподключение

| Сценарий | Что происходит |
|----------|---------------|
| Обрыв соединения (закрытие приложения, потеря сети) | Участник остаётся в комнате. Остальным отправляется `peer-left`. При переподключении с тем же `username` + `roomId`: тот же `peerId`, доставка буферизованных сообщений. |
| Явный `leave` | Участник удаляется навсегда. Повторное подключение создаст нового участника. |
| Перезапуск сервера | Соединения в памяти очищаются. БД сохраняет комнаты и участников. Клиенты должны переподключиться (join). Сессии очищаются при старте. |

### Чек-лист для запуска клиента

1. Загрузить сохранённые комнаты из локального хранилища (`[{roomId, username}, ...]`)
2. Подключиться к серверу по WebSocket
3. Для каждой сохранённой комнаты: отправить `join` с сохранённым `roomId` + `username`
4. Обработать ответ `joined` — обновить список участников
5. Обработать `buffered-messages` — отобразить пропущенные сообщения, затем отправить `ack`
6. Слушать live-сообщения `group-message` / `peer-joined` / `peer-left`
7. Отправлять `ack` периодически с максимальным полученным `messageSeq`
8. При закрытии приложения: WebSocket разрывается автоматически (не нужно отправлять `leave`, если пользователь явно не выходит из комнаты)