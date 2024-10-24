## Aqui são narrados os passos para se obter as credenciais de acesso para o uso do `authenticateWithGoogle`

- Verificar se há como usar uma única credencial para fazer ambos os fluxos de "[Esqueci a senha](Esqueci-a-Senha-com-Gmail)" e "Logins dos Usuários"
- Nas primeiras partes desse passo a passo são bem parecidas com o serviço de "[Esqueci a senha](Esqueci-a-Senha-com-Gmail)"

### **Criar Credenciais OAuth 2.0**
   1. No menu de navegação, vá para **APIs & Services > Credentials** (Credenciais).
   2. Clique em **Create Credentials** (Criar Credenciais) e selecione **OAuth 2.0 Client ID**.
   3. Selecione o tipo de aplicativo como "Web application" (Aplicação Web).
   4. Preencha os campos:
      - **Name** (Nome): Escolha um nome descritivo (ex.: "Nodemailer OAuth2").
      - **Authorized JavaScript origins** (Origens JavaScript autorizadas): Adicione a URL `http://localhost:9200` ou a URL do frontend em produção, se aplicável.
      - **Inclua `http://localhost:8080`.**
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

Agora, você tem o **ID do cliente** e a **Chave secreta do cliente** necessários fazer os logins dos usuários.