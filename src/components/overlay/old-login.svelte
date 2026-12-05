<script lang="ts">
  type Status = 'idle' | 'checking' | 'success' | 'error';

  let domain = $state('');
  let domainStatus = $state<Status>('idle');
  let domainError = $state('');
  let domainFound = $state(false);

  let generatedCode = $state('');
  let verificationStatus = $state<Status>('idle');
  let verificationError = $state('');
  let copied = $state(false);

  let password = $state('');
  let confirmPassword = $state('');
  let showPassword = $state(false);
  let showConfirmPassword = $state(false);
  let passwordError = $state('');

  let registrationDone = $state(false);

  const normalizedDomain = $derived(
    domain
      .trim()
      .replace(/^https?:\/\//, '')
      .replace(/\/.*$/, '')
  );

  const passwordValid = $derived(password.length >= 6);

  const passwordsMatch = $derived(
    password.length > 0 &&
    confirmPassword.length > 0 &&
    password === confirmPassword
  );

  const canCreateAccount = $derived(
    passwordValid && passwordsMatch
  );


  function generateCode() {
    generatedCode =
      'w3aver-verify-' +
      Math.random().toString(36).substring(2, 10);

    verificationStatus = 'idle';
    verificationError = '';
    copied = false;
  }

  async function copyCode() {
    if (!generatedCode) return;

    try {
      await navigator.clipboard.writeText(generatedCode);
      copied = true;

      setTimeout(() => {
        copied = false;
      }, 1800);
    } catch {
      copied = false;
    }
  }

  async function verifyDomainCode() {
    if (!generatedCode) {
      verificationError =
        'Gere um código antes de verificar o domínio.';

      verificationStatus = 'error';
      return;
    }

    verificationError = '';
    verificationStatus = 'checking';

    await new Promise((resolve) => setTimeout(resolve, 1500));

    // Substituir pela verificação real do arquivo no domínio.
    verificationStatus = 'success';
  }

  function validatePassword() {
    if (!passwordValid) {
      passwordError =
        'A senha deve possuir pelo menos 6 caracteres.';

      return false;
    }

    if (!passwordsMatch) {
      passwordError = 'As senhas não coincidem.';
      return false;
    }

    passwordError = '';
    return true;
  }

  function createWebsite() {
    if (!validatePassword()) return;

    registrationDone = true;
  }
</script>

<section class="register">
  <h2 class="register__title">Se torne um criador!</h2>

  <!-- DOMÍNIO -->
  <div class="register__group">
    <h3 class="register__group-title">
      Qual o domínio do seu website?
    </h3>

    <div
      class="register__input-wrapper"
      class:register__input-wrapper--error={domainStatus === 'error'}
    >
      <input
        class="register__input"
        type="text"
        inputmode="url"
        autocomplete="url"
        placeholder="Exemplo: seudominio.com"
        bind:value={domain}
        aria-invalid={domainStatus === 'error'}
        onkeydown={(event) => {
          if (
            event.key === 'Enter' &&
            domainStatus !== 'checking'
          ) {
            checkDomain();
          }
        }}
      />
    </div>



    <button
      type="button"
      class="register__button"
      class:register__button--loading={domainStatus === 'checking'}
      disabled={domainStatus === 'checking'}
      onclick={checkDomain}
    >
      {#if domainStatus === 'checking'}
        <span class="register__spinner"></span>
        Verificando...
      {:else}
        Verificar
      {/if}
    </button>
  </div>

  <!-- LOGIN -->
  {#if domainStatus === 'success' && domainFound}
    <div class="register__group register__group--animated">
      <h3 class="register__group-title">
        Este website já possui uma conta
      </h3>

      <div class="register__password-wrapper">
        <input
          class="register__input"
          type={showPassword ? 'text' : 'password'}
          placeholder="Sua senha"
          autocomplete="current-password"
          bind:value={password}
        />

        <button
          type="button"
          class="register__password-toggle"
          onclick={() => (showPassword = !showPassword)}
        >
          {showPassword ? 'Ocultar' : 'Mostrar'}
        </button>
      </div>

      <button type="button" class="register__forgot">
        Esqueci minha senha
      </button>

      <button
        type="button"
        class="register__button"
      >
        Entrar
      </button>
    </div>








  {:else if domainStatus === 'success' && !domainFound}

    <!-- VERIFICAÇÃO -->
    <div class="register__group register__group--animated">
      <h3 class="register__group-title">
        Certifique que você é dono de {normalizedDomain}
      </h3>

      
        <p class="register__info">
          Adicione o arquivo
          <code>W3averCode.txt</code>
          na raiz do seu site contendo o código abaixo:
        </p>

        {#if !generatedCode}
          <button
            type="button"
            class="register__action-button"
            onclick={generateCode}
          >
            Gerar código de verificação
          </button>
        {:else}
          <div class="register__code-box">
            <code>{generatedCode}</code>

            <button
              type="button"
              class="register__copy-btn"
              class:register__copy-btn--copied={copied}
              onclick={copyCode}
            >
              {copied ? 'Copiado' : 'Copiar'}
            </button>
          </div>

          {#if verificationStatus === 'error'}
            <p class="register__message register__message--error">
              <span>×</span>
              {verificationError}
            </p>
          {/if}

          {#if verificationStatus === 'success'}
            <div
              class="register__message
                register__message--success
                register__status-ok"
            >
              <span>✓</span>
              Domínio verificado com sucesso.
            </div>
          {:else}
            <button
              type="button"
              class="register__action-button
                register__action-button--highlight"
              class:register__action-button--loading={
                verificationStatus === 'checking'
              }
              disabled={verificationStatus === 'checking'}
              onclick={verifyDomainCode}
            >
              {#if verificationStatus === 'checking'}
                <span class="register__spinner"></span>
                Verificando domínio...
              {:else}
                Verificar Domínio
              {/if}
            </button>
          {/if}
        {/if}
      </div>
   
  {/if}



  <!-- SENHA -->
  {#if verificationStatus === 'success' && !registrationDone}
    <div class="register__group register__group--animated">
      <h3 class="register__group-title">
        Crie sua nova senha
      </h3>

      <div class="register__password-wrapper">
        <input
          class="register__input"
          type={showPassword ? 'text' : 'password'}
          placeholder="Sua senha"
          autocomplete="new-password"
          bind:value={password}
          aria-invalid={passwordError !== ''}
        />

        <button
          type="button"
          class="register__password-toggle"
          onclick={() => (showPassword = !showPassword)}
        >
          {showPassword ? 'Ocultar' : 'Mostrar'}
        </button>
      </div>

      <div class="register__password-wrapper">
        <input
          class="register__input"
          type={showConfirmPassword ? 'text' : 'password'}
          placeholder="Confirme sua senha"
          autocomplete="new-password"
          bind:value={confirmPassword}
          aria-invalid={passwordError !== ''}
        />

        <button
          type="button"
          class="register__password-toggle"
          onclick={() =>
            (showConfirmPassword = !showConfirmPassword)
          }
        >
          {showConfirmPassword ? 'Ocultar' : 'Mostrar'}
        </button>
      </div>

      <p class="register__hint">
        Use pelo menos 6 caracteres.
      </p>

      {#if password.length > 0 && !passwordValid}
        <p class="register__message register__message--error">
          <span>×</span>
          A senha ainda é muito curta.
        </p>
      {:else if confirmPassword.length > 0 && !passwordsMatch}
        <p class="register__message register__message--error">
          <span>×</span>
          As senhas não coincidem.
        </p>
      {:else if passwordsMatch}
        <p class="register__message register__message--success">
          <span>✓</span>
          Senhas coincidem.
        </p>
      {/if}

      <button
        type="button"
        class="register__button"
        class:register__button--disabled={!canCreateAccount}
        disabled={!canCreateAccount}
        onclick={createWebsite}
      >
        Cadastrar website
      </button>
    </div>
  {/if}

  {#if registrationDone}
    <div class="register__final register__group--animated">
      <div class="register__final-icon">✓</div>

      <h3>Website cadastrado!</h3>

      <p>
        Seu domínio foi verificado e sua conta está pronta para começar.
      </p>
    </div>
  {/if}
</section>

<style lang="scss">
  .register {

     /*
    width: 92%;
    max-width: 580px;

    display: flex;
    height: fit-content;

    background-color: #0f0f15;

    align-items: center;
    gap: 40px;
    flex-direction: column;
    justify-content: center;

    box-sizing: border-box;


    padding-bottom: 100px;
    padding-top: 100px;

    color: white;

    &__title {
    
      font-size: 2rem;
      font-weight: 680;
      width: 100%;

      padding-bottom: 30px;
      margin: 0;
    }

    &__group {
      width: 100%;

      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    &__group-title {
      font-size: 1.1rem;
      font-weight: 620;

      color: rgba(255, 255, 255, 0.9);

      margin: 0;
    }

    */

    &__input-wrapper,
    &__password-wrapper {
      position: relative;
      width: 100%;
    }
    /*
    &__input {
      width: 100%;
      min-height: 60px;

      padding: 0 14px;

      box-sizing: border-box;

      background-color: #13131a;
      border: 1px solid rgba(255, 255, 255, 0.135);
      border-radius: 24px;

      color: white;
      font-size: 0.9rem;

      outline: none;

      transition:
        border-color 0.18s ease,
        background-color 0.18s ease,
        box-shadow 0.18s ease;

      &::placeholder {
        color: rgba(255, 255, 255, 0.35);
      }


      &:focus {
        border-color: rgba(255, 255, 255, 0.32);
        
      }

      &[aria-invalid='true'] {
        border-color: rgba(239, 68, 68, 0.65);
      }
    }

    &__input-wrapper--error .register__input {
      border-color: rgba(239, 68, 68, 0.65);
    }

     */

    &__password-wrapper {
      .register__input {
        padding-right: 90px;
      }
    }

    &__password-toggle {
      position: absolute;
      top: 50%;
      right: 14px;

      transform: translateY(-50%);

      padding: 0;

      border: 0;
      background: transparent;

      color: rgba(255, 255, 255, 0.4);

      font-size: 0.78rem;

      cursor: pointer;

      transition: color 0.18s ease;

      &:hover {
        color: white;
      }
    }

    /* BUTTONS */

    &__button,
    &__action-button {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 9px;

      min-height: 58px;

      border-radius: 20px;

      font-size: 0.9rem;
      cursor: pointer;

      transition:
        color 0.18s ease,
        background-color 0.18s ease,
        border-color 0.18s ease,
        transform 0.12s ease,
        opacity 0.18s ease;

      &:active:not(:disabled) {
        transform: scale(0.985);
      }

      &:focus-visible {
        outline: 2px solid rgba(255, 255, 255, 0.3);
        outline-offset: 2px;
      }

      &:disabled {
        cursor: default;
      }
    }

    /* Cores originais */

    &__button {
      height: 58px;
      width: 180px;

      background-color: #13131a;
      border: 1px solid rgba(255, 255, 255, 0.135);

      color: gray;

      &:hover:not(:disabled) {
        color: white;
      }

      &:disabled {
        opacity: 0.5;
      }
    }

    &__action-button {
      width: 100%;

      background-color: #13131a;
      border: 1px solid rgba(255, 255, 255, 0.135);

      color: gray;

      &:hover:not(:disabled) {
        color: white;
      }
    }

    &__action-button--highlight {
      background-color: rgb(30, 70, 164);
      border-color: rgb(30, 70, 164);

      color: white;

      &:hover:not(:disabled) {
        background-color: rgb(38, 82, 185);
        border-color: rgb(38, 82, 185);
      }

      &:disabled {
        opacity: 0.5;
      }
    }

    &__button--disabled {
      opacity: 0.45;
      cursor: default;
    }

    /* MESSAGES */

    &__message {
      display: flex;
      align-items: flex-start;
      gap: 8px;

      margin: 0;

      font-size: 0.82rem;
      line-height: 1.4;

      & > span {
        flex-shrink: 0;
        font-weight: 700;
      }

      &--error {
        color: #f87171;
      }

      &--success {
        color: #4ade80;
      }
    }

    /* VERIFICATION */

    &__verification {
      display: flex;
      flex-direction: column;
      gap: 16px;

      background-color: #13131a;

      border: 1px solid rgba(255, 255, 255, 0.135);
      border-radius: 24px;

      padding: 20px 18px;
    }

    &__info {
      margin: 0;

      font-size: 0.88rem;
      line-height: 1.4;

      color: rgba(255, 255, 255, 0.7);

      code {
        background-color: rgba(255, 255, 255, 0.1);

        padding: 2px 6px;

        border-radius: 6px;

        color: white;
      }
    }

    &__code-box {
      display: flex;
      align-items: center;
      justify-content: space-between;

      gap: 12px;

      background-color: #0f0f15;

      border: 1px solid rgba(255, 255, 255, 0.135);
      border-radius: 16px;

      padding: 12px 16px;

      code {
        overflow: hidden;
        text-overflow: ellipsis;

        font-family: monospace;
        font-size: 1rem;

        color: white;
      }
    }

    &__copy-btn {
      flex-shrink: 0;

      background-color: transparent;

      border: 1px solid rgba(255, 255, 255, 0.2);
      border-radius: 14px;

      color: gray;

      padding: 4px 12px;

      font-size: 0.8rem;

      cursor: pointer;

      transition:
        color 0.18s ease,
        border-color 0.18s ease,
        background-color 0.18s ease;

      &:hover {
        color: white;AlreadyUsedDomain
        border-color: white;
      }
    }

    &__copy-btn--copied {
      color: #4ade80;
      border-color: rgba(74, 222, 128, 0.35);
      background-color: rgba(74, 222, 128, 0.05);
    }

    &__hint {
      margin: -2px 0 0;

      color: rgba(255, 255, 255, 0.4);

      font-size: 0.78rem;
    }

    &__forgot {
      width: fit-content;

      padding: 0;

      background: transparent;
      border: 0;

      color: gray;

      font-size: 0.8rem;

      cursor: pointer;

      transition: color 0.18s ease;

      &:hover {
        color: white;
      }
    }

    &__status-ok {
      padding: 8px 0;
    }

    &__spinner {
      width: 14px;
      height: 14px;

      border: 2px solid rgba(255, 255, 255, 0.25);
      border-top-color: currentColor;

      border-radius: 50%;

      animation: register-spin 0.7s linear infinite;
    }

    &__group--animated,
    &__final {
      animation: register-enter 0.25s ease both;
    }

    &__final {
      width: 100%;

      display: flex;
      flex-direction: column;
      align-items: center;

      gap: 10px;

      padding: 30px 20px;

      box-sizing: border-box;

      border: 1px solid rgba(74, 222, 128, 0.15);
      border-radius: 24px;

      background: rgba(74, 222, 128, 0.04);

      text-align: center;

      h3 {
        margin: 0;
        font-size: 1.1rem;
        font-weight: 620;
      }

      p {
        max-width: 380px;

        margin: 0;

        color: rgba(255, 255, 255, 0.58);

        font-size: 0.88rem;
        line-height: 1.5;
      }
    }

    &__final-icon {
      display: flex;
      align-items: center;
      justify-content: center;

      width: 42px;
      height: 42px;

      border-radius: 50%;

      background: rgba(74, 222, 128, 0.1);

      color: #4ade80;

      font-size: 1.1rem;
      font-weight: 700;
    }

    @media (max-width: 600px) {
      width: 92%;

      /* O espaçamento vertical continua equivalente ao original */
      padding-top: 100px;
      padding-bottom: 100px;

      &__title {
        font-size: 1.75rem;
        padding-bottom: 30px;
      }

      &__button {
        width: 100%;
      }

      &__verification {
        padding: 17px;
      }

      &__code-box {
        align-items: stretch;
        flex-direction: column;
      }

      &__copy-btn {
        width: 100%;
      }
    }
  }

  @keyframes register-spin {
    to {
      transform: rotate(360deg);
    }
  }

  @keyframes register-enter {
    from {
      opacity: 0;
      transform: translateY(8px);
    }

    to {
      opacity: 1;
      transform: translateY(0);
    }
  }
</style>
