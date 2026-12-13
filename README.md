# ANITA — Assistente Virtual

Aplicação web local para Windows 10, com interface responsiva e fornecedor de IA configurável.

## O que esta versão já inclui
- Interface de conversa responsiva.
- Histórico recente guardado no navegador.
- Memória editável e controlada pelo utilizador (local ao navegador).
- Respostas por IA através de OpenAI ou Google Gemini.
- Ditado por voz no navegador, quando suportado.
- Leitura das respostas em voz alta, quando suportada.
- Endpoint opcional de pesquisa web através de Tavily.
- Chaves de API mantidas no servidor, nunca no código do navegador.

## O que ainda não é produção
Esta é uma base funcional de desenvolvimento, não um serviço publicado nem uma aplicação móvel final. Não inclui ainda contas de utilizador, sincronização segura da memória entre dispositivos, base de dados multiutilizador, chamadas de voz em tempo real, notificações, nem auditoria de segurança. O histórico e a memória ficam no navegador deste computador. O ditado e a leitura dependem do navegador e das vozes instaladas.

## Instalação no Windows 10

1. Instala Node.js LTS a partir de https://nodejs.org/
2. Extrai o ZIP para uma pasta, por exemplo `C:\ANITA`.
3. Abre essa pasta no Explorador de Ficheiros.
4. Na barra de endereço escreve `cmd` e carrega Enter.
5. Executa:

   ```bash
   npm install
   ```

6. Copia `.env.example` para `.env.local`.
7. Abre `.env.local` no Bloco de Notas e configura um fornecedor:

   **OpenAI**
   ```
   AI_PROVIDER=openai
   OPENAI_API_KEY=a_tua_chave
   OPENAI_MODEL=gpt-4.1-mini
   ```

   **ou Gemini**
   ```
   AI_PROVIDER=gemini
   GEMINI_API_KEY=a_tua_chave
   GEMINI_MODEL=gemini-2.5-flash
   ```

8. Inicia:

   ```bash
   npm run dev
   ```

9. Abre `http://localhost:3000` no Chrome ou Edge.

Para parar, volta à janela do terminal e carrega `Ctrl + C`.

## Pesquisa na internet (opcional)
Para ativar a rota de pesquisa, configura `TAVILY_API_KEY` em `.env.local`. A interface ainda não executa pesquisa automática no chat; esta rota é a fundação para integrar pesquisa com fontes numa próxima etapa.

## Custos e contas
- A aplicação não inclui créditos de IA. O uso das APIs pode ter custos separados da subscrição ChatGPT.
- Nunca partilhes o ficheiro `.env.local` nem publiques chaves.
- Não coloques chaves de API em `app/page.tsx`.

## Próximas etapas antes de publicar
1. Autenticação e perfis individuais.
2. Base de dados e memória encriptada com consentimento.
3. Pesquisa integrada com citações e indicação de fontes.
4. Chamadas de voz em tempo real.
5. PWA/instalação em Android e iPhone.
6. Testes automatizados, limites de utilização, proteção contra abuso e publicação HTTPS.
7. Política de privacidade, cópias de segurança e recuperação de conta.


## Abrir no telemóvel agora (mesma rede Wi-Fi)

1. Liga o computador e o telemóvel à mesma rede Wi-Fi.
2. No computador, inicia a aplicação com:
   ```bash
   npm run dev -- --hostname 0.0.0.0
   ```
3. Descobre o IP local do computador no Windows com `ipconfig` (procura o endereço IPv4 da ligação Wi-Fi, por exemplo `192.168.1.25`).
4. No Chrome do telemóvel, abre `http://IP-DO-COMPUTADOR:3000` substituindo pelo IPv4 real.
5. Mantém o computador ligado e a aplicação em execução.

Se o Windows Firewall perguntar, permite o acesso em rede privada. Não publiques esta porta na internet nem uses redes Wi-Fi públicas para este teste.

## Instalar como aplicação no telemóvel

O projeto inclui manifest e ícones PWA. Depois de publicado num endereço HTTPS, abre o site no Chrome/Edge do telemóvel e usa **Adicionar ao ecrã inicial** ou **Instalar aplicação**. A abertura por IP local em HTTP serve para testar no navegador, mas não garante a instalação PWA.
