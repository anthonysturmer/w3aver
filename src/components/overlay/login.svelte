<script lang="ts">

    let domain = $state('');
    let domain_status = $state(''); 
    type AlreadyUsedDomain = '' | 'used' | 'not-used';
    let already_used_domain = $state<AlreadyUsedDomain>(''); 
    import { log_in } from "../../global/auth.svelte";



    function search_domain() {

        /* PARA MUDAR O LAYOUT ALTERE AQUI: */
        already_used_domain = 'used';
        domain_status = 'ok';

    }



    function check_domain() {

        const normalized_domain = domain.trim().replace(/^https?:\/\//, '').replace(/\/.*$/, '').toLowerCase();


        if (!domain.trim()) {
            domain_status = 'error';
            return
        }

        const domain_regex =  /^(?=.{1,253}$)(?:[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?\.)+[a-zA-Z]{2,}$/;


        if (!domain_regex.test(normalized_domain)) {

            domain_status = 'error';
            return
        }


        
        search_domain()
    }


    let password = $state('');
    let show_password = $state(false);
    let show_confirm_password = $state(false);
    let confirm_password = $state('');
    let password_error = $state('');
    const password_valid = $derived(password.length >= 8);
    const passwords_match = $derived(password.length > 0 && confirm_password.length > 0 && password === confirm_password);
    const can_create_account = $derived(password_valid && passwords_match);


    type VerificationStatus = 'idle' | 'checking' | 'success' | 'error';
    let verification_error = $state('');
    let verification_status = $state<VerificationStatus>('idle');
    let generated_code = $state('');
    let copied = $state(false);

    async function generate_code() {
        generated_code =
        'w3aver-verify-' +
        Math.random().toString(36).substring(2, 10);

        verification_status = 'idle';
        verification_error = '';
        copied = false;
    }
    
    async function copy_code() {
        if (!generated_code) return;

        try {
            await navigator.clipboard.writeText(generated_code);
            copied = true;

        setTimeout(() => {
            copied = false;
        }, 1000);
        } catch {
        copied = false;
        }
    }

    async function verify_website_code() {
        if (!generated_code) {
        verification_error =
            'Gere um código antes de verificar o domínio.';

        verification_status = 'error';
        return;
        }

        verification_error = '';
        verification_status = 'checking';

        await new Promise((resolve) => setTimeout(resolve, 1500));

        // Substituir pela verificação real do arquivo no domínio.
        verification_status = 'success';
    }
</script>

<section class="login">

    <h2 class="login__title">Se torne um criador!</h2>

    <div class="login__group">


        <h3>Qual o domínio do seu website?</h3>

        <input bind:value={domain} class="login__input" type="text" inputmode="url" autocomplete="url" placeholder="Exemplo: seudominio.com"
        
        onkeydown={(event) => {
          if (event.key === 'Enter') {

            check_domain();

          }
        }}>

        {#if domain_status === 'error'}sks.com

            <p class="login__message login__message--error">Digite um domínio válido </p>

        {:else if domain_status === 'ok'}

            <p class="login__message login__message--success">✓ Domínio válido!</p>
        
        {/if}

        <button disabled={domain.trim() == ""} onclick={check_domain} class="login__button">
            Verificar domínio
        </button>


    </div>




    {#if already_used_domain === 'used'} 

        <div class="login__group login__group--animated">

            <h3>Qual a sua senha?</h3>


            <div class="login__password-wrapper">
                <input
                    class="login__input"

                    type={show_password ? 'text' : 'password'}

                    placeholder="Digite sua senha"
                    autocomplete="current-password"
                    bind:value={password}
                />

                <button type="button" class="login__password-toggle"

                    onclick={() => (show_password = !show_password)}

                    >
                    {#if show_password}
        
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-eye preview-icon"><path d="M2.062 12.348a1 1 0 0 1 0-.696 10.75 10.75 0 0 1 19.876 0 1 1 0 0 1 0 .696 10.75 10.75 0 0 1-19.876 0"/><circle cx="12" cy="12" r="3"/></svg>

                    {:else}

                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-eye-closed preview-icon"><path d="m15 18-.722-3.25"/><path d="M2 8a10.645 10.645 0 0 0 20 0"/><path d="m20 15-1.726-2.05"/><path d="m4 15 1.726-2.05"/><path d="m9 18 .722-3.25"/></svg>

                    {/if}
            </button>

            </div>


            <button type="button" class="login__forgot">Esqueci minha senha</button>

            <button disabled={password.length <= 8} type="button" class="login__button login__final-button">Entrar</button>
            
        </div>



    {:else}












    {#if  already_used_domain === 'not-used'}

 <div class="login__group login__group--animated">

      <h3 class="login__group-title">Certifique que você é dono de {domain}</h3>
     
        <p class="login__info">
          Adicione o arquivo
          <code>W3averCode.txt</code>
          na raiz do seu site contendo o código abaixo:
        </p>

        {#if !generated_code}
          <button
            type="button"
            class="login__button"
            onclick={generate_code}
          >
            Gerar código
          </button>
        {:else}
          <div class="login__code-box">
            <code>{generated_code}</code>

            <button
            type="button"
            class="login__copy-btn"
            onclick={copy_code}
            class:login__copy-btn--copied={copied}
            >
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy preview-icon"><rect width="14" height="14" x="8" y="8" rx="2" ry="2"/><path d="M4 16c-1.1 0-2-.9-2-2V4c0-1.1.9-2 2-2h10c1.1 0 2 .9 2 2"/></svg>
            </button>
          </div>

          {#if verification_status === 'error'}
            <p class="login__message login__message--error">
              <span>×
              {verification_error}
            </p>
          {/if}

          {#if verification_status === 'success'}
            <div
              class="login__message
                login__message--success
                login__status-ok"
            >
              <span>✓</span>
              WEbsite verificado com sucesso.
            </div>
          {:else}
            <button
              type="button"
              class="login__button"
              class:login__button--loading={
                verification_status === 'checking'
              }
              disabled={verification_status === 'checking'}
              onclick={verify_website_code}
            >
              {#if verification_status === 'checking'}
                <span class="login__spinner"></span>
                Verificando website...
              {:else}
                Verificar website
              {/if}
            </button>
          {/if}
        {/if}
      </div>
  {/if}
















      {#if verification_status === 'success'}


     <div class="login__group login__group--animated">
    
        <h3 class="login__group-title">Crie sua nova senha</h3>

      <div class="login__password-wrapper">
        <input
          class="login__input"
          type={show_password ? 'text' : 'password'}
          placeholder="Digite sua senha"
          autocomplete="new-password"
          bind:value={password}
          /*aria-invalid={passwordError !== ''}*/
        />

        <button
          type="button"
          class="login__password-toggle"
          onclick={() => (show_password = !show_password)}
        >
        {#if show_password}

            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-eye preview-icon"><path d="M2.062 12.348a1 1 0 0 1 0-.696 10.75 10.75 0 0 1 19.876 0 1 1 0 0 1 0 .696 10.75 10.75 0 0 1-19.876 0"/><circle cx="12" cy="12" r="3"/></svg>

        {:else}

            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-eye-closed preview-icon"><path d="m15 18-.722-3.25"/><path d="M2 8a10.645 10.645 0 0 0 20 0"/><path d="m20 15-1.726-2.05"/><path d="m4 15 1.726-2.05"/><path d="m9 18 .722-3.25"/></svg>

        {/if}
        </button>
      </div>

      <div class="login__password-wrapper">
        <input
          class="login__input"
          type={show_confirm_password ? 'text' : 'password'}
          placeholder="Confirme sua senha"
          autocomplete="new-password"
          bind:value={confirm_password}
          aria-invalid={password_error !== ''}
        />

        <button
          type="button"
          class="login__password-toggle"
          onclick={() =>
            (show_confirm_password = !show_confirm_password)
          }
        >

        {#if show_confirm_password}

            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-eye preview-icon"><path d="M2.062 12.348a1 1 0 0 1 0-.696 10.75 10.75 0 0 1 19.876 0 1 1 0 0 1 0 .696 10.75 10.75 0 0 1-19.876 0"/><circle cx="12" cy="12" r="3"/></svg>

        {:else}

            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-eye-closed preview-icon"><path d="m15 18-.722-3.25"/><path d="M2 8a10.645 10.645 0 0 0 20 0"/><path d="m20 15-1.726-2.05"/><path d="m4 15 1.726-2.05"/><path d="m9 18 .722-3.25"/></svg>

        {/if}

          
        </button>
      </div>

      <p class="login__hint">
        Use pelo menos 8 caracteres.
      </p>

      {#if password.length > 0 && !password_valid}

        <p class="login__message login__message--error">A senha ainda é muito curta.</p>
      
        {:else if confirm_password.length > 0 && !passwords_match}
        
        <p class="login__message login__message--error">As senhas não coincidem</p>
      
      {:else if passwords_match}

        <p class="login__message login__message--success">✓ Senhas coincidem</p>
     
      {/if}

      <button
        type="button"
        class="login__button login__final-button"
        class:login__button--disabled={!can_create_account}
        disabled={!can_create_account}
        onclick={() => log_in()}
      >
      Cadastrar website
      </button>
    </div>

    {/if}

    {/if}








</section>

<style lang="scss">

.login {

    width: 92%;
    
    max-width: 580px;
    display: flex;
    height: fit-content;
    
    align-items: center;
    gap: 40px;
    flex-direction: column;
    justify-content: center;
    box-sizing: border-box;
    padding-bottom: 100px;
    padding-top: 100px;
    color: white;
    background-color: red;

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
    animation: login-enter 0.25s ease both;
      gap: 14px;
    }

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

    &__message {

      display: flex;
      align-items: flex-start;
      gap: 8px;
      margin: 0;
      font-size: 0.82rem;
      line-height: 1.4;

      &--error {
        color: #f87171;
      }

      &--success {
        color: #4ade80;
      }
    }



    &__button {
    
        border-radius: 20px;
        height: 58px;
        width: 180px;
        background-color: #13131a;
        border: 1px solid rgba(255, 255, 255, 0.135);
        color: rgb(218, 218, 218);
        


      &:disabled {
        opacity: 0.5;
      }
    }


    &__final-button {

      background-color: rgb(30, 70, 164);
      border-color: rgb(30, 70, 164);
      color: white;

    &:disabled {
        opacity: 0.5;
    }
    }

    &__password-toggle {

      position: absolute;
      top: 50%;
      right: 24px;
      transform: translateY(-50%);
      padding: 0;
      border: 0;
      background: transparent;
      cursor: pointer;
      transition: color 0.18s ease;

      & svg {

        width: 22px;

        & path, circle {
            color: rgb(63, 63, 63);
        }
        

      }
    }

    &__password-wrapper {
        position: relative;

      .login__input {
        padding-right: 90px;
      }
    }

    &__forgot {
      width: fit-content;
      padding: 0;
      background: transparent;
      border: 0;
      color: rgba(255, 255, 255, 0.4);
      font-size: 0.8rem;

      &:hover {
        text-decoration: underline;
      }
    }

    &__group--animated,
    &__final {
      animation: login-enter 0.25s ease both;
    }


    &__hint {
        
      color: rgba(255, 255, 255, 0.4);
      font-size: 0.78rem;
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
    
      background-color: transparent;
      border: 0px;

      & svg {
        
        width: 18px;
        height: 18px;

        & path, rect {
            
            color: rgb(50, 50, 50);
        }

      }
      
    }

    &__copy-btn--copied {

        & svg {
        
        & path, rect {
            
            color: #4ade80;
        }

     
    }

}


  @keyframes login-enter {
    
    from {
      opacity: 0;
      transform: translateY(8px);
    }

}

}

</style>