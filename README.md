# Laralabs Tools Desktop

Aplicativo desktop gratuito e multiplataforma (**Windows**, **Linux** e **macOS**) para acessar toda a suíte **Laralabs Tools** em janelas nativas com **login único (SSO)** compartilhado.

## Download

Baixe a versão mais recente na página oficial de releases:

👉 **[Baixar a última versão (Latest Release)](https://github.com/laraantunes/laralabs-tools-releases/releases/latest)**

### Qual arquivo escolher?

| Sistema Operacional | Arquivo na Release | Observação |
| :--- | :--- | :--- |
| **Windows** (64-bit) | `LaraLabs.Tools.Setup.*.exe` | Instalador completo — cria os 9 atalhos no Menu Iniciar. |
| **Linux** (Ubuntu / Debian / Mint) | `laralabs-tools-desktop_*_amd64.deb` | Instala os 9 atalhos automaticamente no menu de aplicativos. |
| **Linux** (outras distros) | `LaraLabs.Tools-*.AppImage` | Executável portátil (não precisa instalar). |
| **macOS** (Apple Silicon — M1/M2/M3/M4) | `LaraLabs.Tools-*-arm64.dmg` | Arraste o app para a pasta **Aplicativos**. |
| **macOS** (Intel) | `LaraLabs.Tools-*.dmg` *(sem `arm64`)* | Arraste o app para a pasta **Aplicativos**. |

---

## Instruções para a primeira execução

Como o **Laralabs Tools** é um projeto gratuito e os instaladores ainda não possuem assinatura digital paga, o Windows e o macOS podem exibir um aviso padrão de segurança na primeira vez que você abrir o arquivo. Esse procedimento só precisa ser feito **uma única vez**:

### Windows (SmartScreen)
1. Execute o arquivo `.exe` baixado.
2. Caso apareça a tela azul *"O Windows protegeu o computador"*, clique em **Mais informações**.
3. Clique em **Executar assim mesmo** e siga o instalador normalmente.
4. Após instalado, todos os 9 aplicativos ficarão disponíveis em **Menu Iniciar → Laralabs Tools** e abrirão normalmente sem novos avisos.

### macOS (Gatekeeper)
1. Abra o arquivo `.dmg` e arraste o **Laralabs Tools** para a pasta **Aplicativos**.
2. Ao abrir pela primeira vez, se o macOS avisar que o aplicativo é de um desenvolvedor não identificado:
   - Feche o aviso e abra **Ajustes do Sistema → Privacidade e Segurança**.
   - Role até a seção **Segurança** e clique em **Abrir Mesmo Assim** ao lado de *Laralabs Tools*.
3. Confirme com sua senha ou Touch ID. Nas próximas vezes o aplicativo abrirá diretamente.

### Linux
- **Ubuntu / Debian / Mint (`.deb`):** dê dois cliques no arquivo ou instale pelo terminal:
  ```bash
  sudo apt install ./laralabs-tools-desktop_*_amd64.deb
  ```
- **AppImage:** dê permissão de execução ao arquivo antes de abrir:
  ```bash
  chmod +x LaraLabs.Tools-*.AppImage
  ./LaraLabs.Tools-*.AppImage
  ```

---

## Aplicativos incluídos

Ao instalar, você tem acesso a toda a suíte em janelas independentes e com sessão sincronizada via **Identity**:

- **Laralabs Identity (Hub)** — [identity.laralabs.dev](https://identity.laralabs.dev)
- **Boxes** — [boxes.laralabs.dev](https://boxes.laralabs.dev)
- **Central** — [central.laralabs.dev](https://central.laralabs.dev)
- **Crayon** — [crayon.laralabs.dev](https://crayon.laralabs.dev)
- **Desks** — [desks.laralabs.dev](https://desks.laralabs.dev)
- **Iris** — [iris.laralabs.dev](https://iris.laralabs.dev)
- **Lizta** — [lizta.laralabs.dev](https://lizta.laralabs.dev)
- **Notya** — [notya.laralabs.dev](https://notya.laralabs.dev)
- **Thoth** — [thoth.laralabs.dev](https://thoth.laralabs.dev)

### Dicas de uso
- **Atalho rápido na bandeja (Tray):** clique no ícone do Laralabs Tools perto do relógio (ou com o botão direito no ícone do Dock no macOS) para alternar rapidamente entre qualquer um dos 9 aplicativos.
- **Sempre atualizado:** os aplicativos carregam diretamente a versão de produção em `*.laralabs.dev`, então novidades e correções aparecem automaticamente sem precisar reinstalar.
