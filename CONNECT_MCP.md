# Connect Heard It to a local MCP client

1. Install Heard It 1.3.0 Build 52 or later in **Applications** and open it.
2. Open **Settings → Extensions → Library Connection**. Choose **Copy MCP configuration**.
3. Add the configuration under `mcpServers` in a desktop client that can launch a local stdio server. If other servers already exist, add only the `heard-it` entry. With Codex CLI, the equivalent is:

   ```sh
   codex mcp add heard-it -- "/Applications/Heard It.app/Contents/Helpers/heardit-mcp"
   ```
4. Enable **Read and search** in Heard It and keep the app open. Ask the client to search for a phrase that you already saved. Enable **Add to Inbox** or **Propose and apply edits** when you need them.
5. For edits, open **Access & Activity**, select the pending batch and approve it after reviewing the changes. Disable scopes in Heard It whenever you want to stop access.

Heard It talks to the MCP client locally. The switches apply to MCP clients authorized to run under the same Mac account. Your client may send the text it receives to its provider. The local server works without a Heard It account or API key. After a full restore or reset, you can review and re-enable the permissions in the app.

## Подключение на Mac

1. Установите Heard It 1.3.0, сборка 52 или новее, в **Applications** и откройте его.
2. В **Настройки → Расширения → Подключение библиотеки** нажмите **Скопировать настройки MCP**.
3. Добавьте запись `heard-it` в список `mcpServers` клиента с поддержкой локального MCP через stdio. Для Codex CLI подойдёт команда выше.
4. Включите **Чтение и поиск**, оставьте Heard It открытым и попросите клиента найти сохранённую фразу. Добавление и правки включаются отдельно.
5. Перед применением правок откройте пакет в Heard It и подтвердите его. Права можно отозвать там же. После полного восстановления или сброса профиля доступ нужно разрешить заново.

Heard It передаёт данные клиенту локально. Переключатели действуют для локальных клиентов этой учётной записи Mac. Клиент может передавать полученный текст своему провайдеру. Для подключения не нужен отдельный аккаунт или API-ключ Heard It.
