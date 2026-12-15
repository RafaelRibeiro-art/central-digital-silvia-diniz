# Como publicar o StudyOS Obra como PWA no GitHub Pages

Esse pacote tem 5 arquivos:
- `index.html` — o app completo (mesmo que você já usa, com o PWA já configurado)
- `manifest.json` — diz ao celular que isso é um app instalável
- `service-worker.js` — permite o app funcionar offline
- `icon-192.png` e `icon-512.png` — os ícones do app

## Passo a passo (GitHub Pages)

1. **Crie um repositório novo no GitHub**
   - Acesse github.com → botão verde "New repository"
   - Nome sugerido: `palazzo-sfd` (pode ser outro)
   - Marque como **Público** (necessário pro GitHub Pages gratuito)
   - Crie o repositório

2. **Suba os 5 arquivos**
   - Dentro do repositório, clique em "Add file" → "Upload files"
   - Arraste os 5 arquivos desse pacote (todos soltos na raiz, não dentro de pasta)
   - Clique em "Commit changes"

3. **Ative o GitHub Pages**
   - No repositório, vá em **Settings** → **Pages** (menu lateral esquerdo)
   - Em "Source", selecione a branch `main` e a pasta `/ (root)`
   - Clique em **Save**
   - Espere 1-2 minutos — o GitHub mostra a URL final, algo como:
     `https://SEU-USUARIO.github.io/palazzo-sfd/`

4. **Instale no iPhone/Android**
   - Abra essa URL no **Safari** (iPhone) ou **Chrome** (Android)
   - iPhone: toque no ícone de compartilhar → "Adicionar à Tela de Início"
   - Android: o Chrome geralmente mostra sozinho um banner "Instalar app" — ou toque no menu (⋮) → "Instalar app" / "Adicionar à tela inicial"
   - Pronto — agora é um app de verdade: ícone próprio, tela cheia, funciona offline.

## Atualizando o app depois

Sempre que eu (Claude) te mandar uma nova versão do `index.html`, é só repetir o passo 2 (upload do arquivo novo, substituindo o antigo) — o GitHub Pages atualiza sozinho em 1-2 minutos.

## Importante

- Os dados (cronograma, levantamento, compras, fotos, anexos) continuam salvos **no aparelho de cada pessoa**, não no GitHub. O GitHub Pages só hospeda o "app" em si — publicar aqui não cria compartilhamento de dados entre usuários.
- Se no futuro vocês quiserem que todo mundo veja os mesmos dados em tempo real, aí sim precisa de um banco de dados na nuvem — é um projeto à parte, mas totalmente possível de fazer depois.
