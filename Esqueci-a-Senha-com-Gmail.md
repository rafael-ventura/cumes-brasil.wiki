## Aqui são narradas os passos usados para se obter os tokens de acesso.

### **Ativar a API Gmail**
   1. No painel de navegação à esquerda, vá para **APIs & Services > Library** (Biblioteca).
   2. Pesquise por "Gmail API".
   3. Clique em **Gmail API** e depois em **Enable** (Ativar).

### **Criar Credenciais OAuth 2.0**
   1. No menu de navegação, vá para **APIs & Services > Credentials** (Credenciais).
   2. Clique em **Create Credentials** (Criar Credenciais) e selecione **OAuth 2.0 Client ID**.
   3. Selecione o tipo de aplicativo como "Web application" (Aplicação Web).
   4. Preencha os campos:
      - **Name** (Nome): Escolha um nome descritivo (ex.: "Nodemailer OAuth2").
      - **Authorized JavaScript origins** (Origens JavaScript autorizadas): Adicione a URL `http://localhost:9200` ou a URL do frontend em produção, se aplicável.
      - **Inclua `http://localhost:8080`.**
      - **Authorized redirect URIs** (URIs de redirecionamento autorizados): Inclua `https://developers.google.com/oauthplayground`.
   5. Clique em **Create** (Criar).
   6. Você verá uma janela pop-up com o **Client ID** e o **Client Secret**. Copie e salve-os em um lugar seguro.

### **Configurar a Tela de Consentimento OAuth**
   1. No menu do Google Cloud Console, vá para **APIs & Services > OAuth consent screen** (Tela de Consentimento OAuth).
   2. Selecione **Internal** (Interno) ou **External** (Externo), dependendo do acesso que deseja permitir. 
      - Para desenvolvimento inicial, **Internal** (Interno) é suficiente, mas limita o acesso apenas aos membros da organização.
   3. Preencha as informações necessárias, incluindo o nome do aplicativo, suporte ao usuário, e-mail do desenvolvedor, e outras informações opcionais.
   4. Clique em **Save and Continue** (Salvar e Continuar).
   5. Na seção **Test users** (Usuários de Teste), adicione o e-mail da conta Google que você usará para gerar os tokens e para enviar e-mails de recuperação de senha.
   6. Clique em **Save** (Salvar) para finalizar.

### **Acessar o OAuth 2.0 Playground**
   - Link: [OAuth 2.0 Playground](https://developers.google.com/oauthplayground/)

### **Configurar o OAuth Playground para Usar Suas Credenciais**
   1. No canto superior direito do OAuth Playground, clique no ícone de configurações (⚙️).
   2. Marque a opção **Use your own OAuth credentials** (Usar suas próprias credenciais OAuth).
   3. Preencha os campos:
      - **OAuth Client ID**: Insira o **Client ID** gerado no Google Cloud Console.
      - **OAuth Client Secret**: Insira o **Client Secret**.
   4. Clique em **Close** (Fechar) para salvar as configurações.

### **Selecionar a API Gmail no OAuth Playground**
   1. Na seção **Step 1: Select & Authorize APIs**:
      - No campo de pesquisa, digite `https://mail.google.com/` para encontrar o escopo da API Gmail.
      - Marque a opção `https://mail.google.com/`.
   2. Clique em **Authorize APIs** (Autorizar APIs).

### **Conceder Permissão para o App**
   1. Você será redirecionado para a tela de login do Google.
   2. Faça login com o e-mail que você adicionou como **Usuário de Teste**.
   3. Clique em **Allow** (Permitir) para conceder as permissões necessárias.

### **Trocar o Código de Autorização por Tokens**
   1. Após autorizar, você será redirecionado de volta ao OAuth Playground.
   2. Na seção **Step 2: Exchange authorization code for tokens** (Trocar código de autorização por tokens):
      - O campo "Authorization Code" estará preenchido.
      - Clique em **Exchange authorization code for tokens** (Trocar código de autorização por tokens).
   3. Você verá o **Access Token** e o **Refresh Token** gerados.

### **Salvar o Refresh Token**
   1. Copie o **Refresh Token** e o **Access Token**.
   2. Use esses tokens para configurar o `nodemailer` em sua aplicação para envio de e-mails de recuperação de senha.

Agora, você tem o **Access Token** e o **Refresh Token** necessários para integrar o envio de e-mails com o Gmail usando o OAuth 2.0 na sua aplicação.