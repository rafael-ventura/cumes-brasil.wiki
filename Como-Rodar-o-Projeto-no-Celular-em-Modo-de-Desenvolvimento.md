# Como Rodar o Projeto Localmente e Torná-lo Acessível pelo Celular

Este guia descreve como rodar o projeto localmente na sua máquina e deixá-lo acessível pelo celular na mesma rede local (Wi-Fi).

## 1. Verificações Iniciais

### Backend
Verifique se o servidor está configurado para escutar em todas as interfaces. No arquivo `server.ts` ou `server.js`, o código **já deve estar** da seguinte forma:

```typescript
const PORT = process.env.PORT || 8080;

app.listen(PORT, '0.0.0.0', () => {
  console.log(`Server is running on port ${PORT}`);
});
```

Se já estiver assim, não é necessário alterar. Essa configuração permite que o servidor seja acessível de qualquer dispositivo na rede local.

### Frontend
No arquivo `package.json` dentro da pasta `frontend`, verifique se o script de desenvolvimento está configurado corretamente para aceitar conexões externas. O código **já deve estar** assim:

```json
"dev": "quasar dev -m pwa --hostname 0.0.0.0"
```

Isso permitirá que o Quasar sirva a aplicação PWA e seja acessível por dispositivos na mesma rede local.

## 2. Alteração Necessária: Arquivo `.env` do Frontend

A única alteração que você deve fazer é no arquivo `.env` dentro da pasta `frontend`. 

### Passos:

1. **Localizar o IP da sua máquina**:
   - Rode o comando `ipconfig` no terminal (Windows) ou `ifconfig` (Linux/Mac).
   - Procure pelo seu endereço **IPv4**.

2. **Atualizar o arquivo `.env`**:
   - Antes, o arquivo estava assim:
   ```bash
   VITE_APP_API_URL=http://localhost:8080/api
   VITE_APP_SERVER_IP=http://localhost:8080
   ```

   - Após a alteração, ele deve ficar assim:
   ```bash
   VITE_APP_API_URL=http://<SEU_IP>:8080/api
   VITE_APP_SERVER_IP=http://<SEU_IP>:8080
   ```

   Onde `<SEU_IP>` é o IPv4 da sua máquina (ex: `192.168.1.147`). A porta continua `8080`.

   - **VITE_APP_API_URL**: Conecta com a API backend.
   - **VITE_APP_SERVER_IP**: Usado para conectar o servidor de imagens/assets.

## 3. Executar o Projeto

### Backend:
1. No diretório do backend, execute:
   ```bash
   npm run start
   ```

### Frontend:
1. No diretório do frontend, execute:
   ```bash
   npm run dev
   ```

### 4. Acessar via Celular

- Certifique-se de que seu celular está conectado à mesma rede Wi-Fi.
- No navegador do celular, acesse:
  ```bash
  http://<SEU_IP>:9200
  ```

Agora, o frontend e o backend estarão acessíveis pelo seu celular na rede local.

## Resumo:

1. **Verifique o backend**: O `app.listen` deve estar configurado como `0.0.0.0`.
2. **Verifique o frontend**: O `package.json` deve usar `--hostname 0.0.0.0`.
3. **Atualize o `.env`**: Substitua `localhost` pelo seu IP local no arquivo `.env`.
4. **Rode o projeto**: Use os comandos `npm run start` para o backend e `npm run dev` para o frontend.
