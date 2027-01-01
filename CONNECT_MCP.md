# Connect Heard It to a local MCP client

1. Install Heard It 1.3.0 Build 53 or later in **Applications** and open it.
2. Open **Settings → Extensions → Library Connection**. Choose **Copy MCP configuration**.
3. Add the configuration under `mcpServers` in a desktop client that can launch a local stdio server. If other servers already exist, add only the `heard-it` entry. With Codex CLI, the equivalent is:

   ```sh
   codex mcp add heard-it -- "/Applications/Heard It.app/Contents/Helpers/heardit-mcp"
   ```
4. Enable **Read and search** in Heard It and keep the app open. Ask the client to search your library or inspect your practice queue. Enable **Add entries** to create Inbox captures or ready Library cards in batches.
5. Enable **Edit library** once when you want the client to edit phrases, meanings, examples, translations, encounters, archive state, practice flags, or your daily new-meaning goal directly without approving each batch. Every batch is recorded in **Activity** with before/after details and seven-day **Undo**. Disable any switch in Heard It whenever you want to revoke access immediately.

**Upgrading from Build 52:** Your previous **Read and search** and **Add** choices carry over when compatible. Because **Edit library** now applies batches directly without per-batch approval, enable **Edit library** once after upgrading; any older pending Build 52 approval is ignored. If your MCP client was already connected to Build 52, restart or reload the `heard-it` MCP server in your client so it discovers the updated Build 53 tool schemas (`edit_entries`, `practice_queue`, `update_learning_settings`, and extended `get_entries` / `add_to_inbox` fields).

Heard It talks to the MCP client locally. The switches apply to local MCP clients running under the same Mac account. Your client may send the text it receives to its provider. The local server works without a Heard It account or API key. After a full restore or reset, all MCP permissions are revoked until you review and re-enable them in the app.

## Подключение на Mac

1. Установите Heard It 1.3.0, сборка 53 или новее, в **Applications** и откройте его.
2. В **Настройки → Расширения → Подключение библиотеки** нажмите **Скопировать настройки MCP**.
3. Добавьте запись `heard-it` в список `mcpServers` клиента с поддержкой локального MCP через stdio. Для Codex CLI подойдёт команда выше.
4. Включите **Чтение и поиск**, оставьте Heard It открытым и попросите клиента найти сохранённую фразу или показать очередь практики. Включите **Добавление записей**, чтобы добавлять новые фразы во «Входящие» и готовые карточки в «Библиотеку» пачками.
5. Включите **Редактирование библиотеки** один раз, чтобы клиент мог напрямую менять фразы, значения, примеры, переводы, контексты, архив, участие в практике и дневную цель без подтверждения каждого пакета. Все изменения сохраняются в **Истории операций** с подробностями до/после и возможностью отмены в течение семи дней. Права можно отозвать там же в любой момент — ограничение действует сразу.

**При обновлении со сборки 52:** прежние разрешения на чтение и добавление переносятся, если совместимы. Поскольку **Редактирование библиотеки** теперь применяет пакеты напрямую без подтверждения каждого пакета, включите этот переключатель один раз после обновления; старые ожидающие подтверждения из сборки 52 не сработают. Если ваш MCP-клиент уже был подключён к сборке 52, перезапустите или перезагрузите MCP-сервер `heard-it` в клиенте, чтобы он получил обновлённые схемы инструментов сборки 53 (`edit_entries`, `practice_queue`, `update_learning_settings` и расширенные поля `get_entries` / `add_to_inbox`).

Heard It передаёт данные клиенту локально. Переключатели действуют для локальных клиентов этой учётной записи Mac. Клиент может передавать полученный текст своему провайдеру. Для подключения не нужен отдельный аккаунт или API-ключ Heard It. После полного восстановления или сброса профиля доступ отзывается и его нужно разрешить заново.
