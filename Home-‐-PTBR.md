# Guia de Uso - Nightbot SR Plugin para OBS

Este plugin integra o sistema de **Song Request (AutoDJ)** do Nightbot diretamente no OBS Studio, permitindo que você controle a música, gerencie a fila e mostre o que está tocando sem precisar sair da interface do OBS.

## Images
1. Dock:  
![Screenshot_24](https://github.com/user-attachments/assets/e817f61a-0c7e-4c77-a74a-6e4fd51facb6)

1. Song Request dialog:  
![Screenshot_25](https://github.com/user-attachments/assets/bfb1028e-2c25-4425-a91e-708ddbf52b3b)

1. Settings:  
![Screenshot_26](https://github.com/user-attachments/assets/5b17f765-5c76-41c2-82e2-01ce170dc785)

---

## Instalação

1. Vá até a aba **[Releases](../../releases)** deste repositório.
2. Baixe o instalador apropriado para o seu sistema operacional:
   - **Windows:** `*-windows-x64-setup.exe`
   - **macOS:** `*-macos-universal.pkg`
   - **Linux (Ubuntu):** `*-ubuntu-*-x86_64.deb`
3. Execute o instalador e siga as instruções.
4. Abra (ou reinicie) o OBS Studio.

---

## Configuração Inicial

### 1. Abrir a Dock
Após instalar, o plugin adiciona uma nova "Dock" (Painel) ao OBS.
- Vá no menu superior: **Docks (Paineis)** > **Nightbot SR**.
- Uma nova janela aparecerá. Você pode arrastá-la e fixá-la em qualquer lugar da interface do OBS.

### 2. Autenticação
Para que o plugin controle seu Nightbot, é necessário conectar sua conta:
1. Na dock do Nightbot SR, clique no botão **Configurações** (ícone de engrenagem ⚙️) ou vá em **Ferramentas** > **Configurações do Nightbot SR**.
2. Clique no botão **Conectar**.
3. Uma página abrirá no seu navegador padrão. Faça login com sua conta do Nightbot e autorize o aplicativo.
4. Após a confirmação, o plugin estará conectado.

### Requisito Importante (Áudio)
O plugin atua como um **controle remoto**. O áudio **não** sai de dentro do plugin, ele sai da página do AutoDJ do Nightbot no seu navegador.

1. **Mantenha a página do Nightbot AutoDJ aberta** no seu navegador.
2. No OBS, certifique-se de que você tem uma fonte de **Captura de Saída de Áudio** (ou Captura de Áudio de Aplicativo) configurada para capturar o som do seu navegador/desktop, para que a live possa ouvir a música.

---

## Funcionalidades da Dock

A interface foi desenhada para ser simples e direta:

### Controles de Reprodução
- ▶️ **Play/Pause:** Inicia ou pausa a reprodução da música no Nightbot.
- ⏭️ **Skip:** Pula a música atual.
- 🔊 **Volume:** Slider para controlar o volume do player do Nightbot.
- 🔄 **Refresh:** Atualiza manualmente a lista da fila.

### Gerenciamento de Pedidos (Song Requests)
- ✅/❌ **Toggle SR:** O botão pequeno ao lado do volume ativa ou desativa o recebimento de novos pedidos de música pelos espectadores.
- 📂 **Adicionar Música:** Abre uma janela para você pedir uma música diretamente (via URL do YouTube ou termo de pesquisa).

### Lista da Fila
A tabela mostra as próximas músicas.
- **Promover (Seta p/ Cima):** Move a música selecionada para ser a próxima a tocar.
- **Deletar (Lixeira):** Remove a música da fila.

---

## Exibindo "Tocando Agora" na Live

O plugin pode atualizar automaticamente uma fonte de texto no OBS com o nome da música atual.

1. Crie uma fonte de **Texto (GDI+)** (ou FreeType 2 no Linux/Mac) na sua cena. Dê um nome, por exemplo: `MusicaAtual`.
2. Vá nas **Configurações do Nightbot SR** (Ferramentas > Configurações do Nightbot SR).
3. Em **Fonte de Texto**, selecione `MusicaAtual` na lista.
4. (Opcional) Personalize o **Formato do Texto**.
   - Variáveis disponíveis:
     - `{music}`: Título da música.
     - `{artist}`: Nome do artista/canal.
     - `{user}`: Nome de quem pediu.
     - `{time}`: Duração da música.
   - *Exemplo:* `🎵 {music} - Pedido por: {user}`

### Salvar em Arquivo
Se preferir usar um arquivo de texto (para usar em outros programas ou widgets externos):
1. Nas configurações, marque **Salvar 'Tocando Agora' para arquivo**.
2. Escolha o local e nome do arquivo `.txt`.

---

## Teclas de Atalho (Hotkeys)

Você pode controlar o Nightbot mesmo com o OBS minimizado ou enquanto joga, usando atalhos globais.

1. Vá em **Configurações** do OBS > **Teclas de Atalho**.
2. Procure por "Nightbot".
3. Defina teclas para:
   - `Nightbot SR: Retomar Música`
   - `Nightbot SR: Pausar Música`
   - `Nightbot SR: Pular Música`

---

## Solução de Problemas Comuns

**A música está tocando no plugin (o tempo corre), mas não sai som.**
- Verifique se a página do Nightbot AutoDJ está aberta no navegador. O plugin apenas controla aquela página.
- Verifique se o navegador não está mutado no mixer de volume do Windows.

**O botão de Play/Pause não funciona.**
- Certifique-se de que você está autenticado.
- Tente clicar no botão "Refresh".

**Erro de Autenticação / Token Expirado.**
- Vá nas configurações do plugin e clique em **Desconectar**, depois conecte novamente para gerar um novo token.
