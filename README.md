<p align="center">
  <img src="docs/logo.png" width="128" alt="DemonToolBox">
</p>

<h1 align="center">DemonToolBox</h1>

<p align="center">
  Editor de saves do <b>Demon's Souls</b> (Remake) para <b>PS5</b> (save decifrado).<br>
  Veja seus personagens, edite atributos e inventário e importe personagens de um save para outro.
</p>

<p align="center">
  <a href="https://github.com/ajcorrea/DemonToolBox/releases/latest"><b>⬇ Baixar a versão mais recente</b></a>
  ·
  <a href="#english">English</a>
</p>

---

<p align="center">
  <img src="docs/telas/personagem.png" width="860" alt="Personagem">
</p>

## O que ele faz

- **Abre o save do PS5 já decifrado**: a pasta com as pastas `SAVEDATA0PlayerProfile0` a `9` (ou `sdimg_SAVEDATA0PlayerProfileN`), cada uma com o arquivo `USR-DATA`.
- **Mostra os 10 slots** do save, como no menu *Load Game* do jogo: nome, Soul Level, classe, ciclo (NG), tempo de jogo e data do último save.
- **Edita o personagem.**
  - Nome, classe, ciclo (NG), Souls e Demons killed.
  - Os 8 atributos: Vitality, Intelligence, Endurance, Strength, Dexterity, Magic, Faith e Luck, do mínimo da classe até 99.
  - O Soul Level é recalculado sozinho.
  - Mostra o equipamento, HP, MP, Stamina e a Character Tendency.
- **Inventário e Stockpile Thomas.**
  - Todos os itens com imagem: consumíveis, materiais, Demon's Souls, itens-chave, armas, escudos, catalisadores, munição, armaduras e anéis.
  - Busca por nome ou código e filtro por categoria.
  - Muda a quantidade de consumíveis, materiais e munição, dentro do limite do jogo.
  - Muda e repara a durabilidade de armas e armaduras.
- **Mostra o que mudou.** Cada alteração fica marcada com o valor de antes e pode ser desfeita até você salvar.
- **Importa personagens** de outro save, vários de uma vez, para um slot vazio ou por cima de um existente. Num slot vazio, o perfil novo é criado ao salvar.
- **Checksum recalculado** e **backup automático** antes de gravar. O que foi gravado é conferido.
- **Português (Brasil) e English.** Os nomes do jogo ficam sempre no original em inglês.
- **Atualização automática**: o app avisa quando sai uma versão nova.

## Telas

| Início | Saves |
|---|---|
| <img src="docs/telas/inicio.png" alt="Início"> | <img src="docs/telas/saves.png" alt="Saves"> |

| Personagem | Inventário |
|---|---|
| <img src="docs/telas/personagem.png" alt="Personagem"> | <img src="docs/telas/inventario.png" alt="Inventário"> |

| Armas | Importar personagem |
|---|---|
| <img src="docs/telas/inventario-armas.png" alt="Armas"> | <img src="docs/telas/importar.png" alt="Importar personagem"> |

## Como usar

1. Baixe o `DemonToolBox.exe` na página de [Releases](https://github.com/ajcorrea/DemonToolBox/releases/latest).
2. Tenha o save do Demon's Souls **já decifrado**: a pasta com as pastas `SAVEDATA0PlayerProfile`.
3. Abra o app e clique em **Abrir pasta do save**, ou arraste a pasta para a janela.
4. Escolha o personagem e edite.
5. Clique em **Salvar**. O botão fica tracejado quando há alterações. A janela mostra tudo o que vai mudar, e **Guardar backup antes de salvar** já vem marcado.
6. Leve as pastas de volta para o console pelo mesmo caminho que você usou para tirá-las. Se importou para um slot vazio, leve também a pasta nova.

Na primeira execução, o app baixa o **pacote de imagens** (~5 MB) e guarda em `%LOCALAPPDATA%\DemonToolBox`. Depois disso, as imagens funcionam sem internet.

## Requisitos

- Windows 10 (versão 1903 ou mais nova) ou Windows 11, 64 bits
- Nada para instalar: é um único `.exe`. Ele usa o .NET Framework 4.8, que já faz parte do Windows

## Segurança do seu save

- Nada é gravado enquanto você edita. Os arquivos só mudam quando você clica em **Salvar**.
- Antes de gravar, o app copia os arquivos atuais para `%APPDATA%\DemonToolBox\backups`.
- Só os `USR-DATA` que mudaram são regravados, com o checksum recalculado. A pasta de opções (`SAVEDATA0OptionsProfile0`) e o `sce_sys` dos perfis existentes não são tocados.
- **Recomendação:** teste o save editado no jogo antes de apagar o original.
- **Modo online:** valores fora do normal podem chamar atenção. Na dúvida, jogue offline com o save editado.

## Conferir o download

Cada release traz um `SHA256SUMS.txt`. No PowerShell:

```powershell
Get-FileHash .\DemonToolBox.exe -Algorithm SHA256
```

O valor tem que ser igual ao do arquivo `SHA256SUMS.txt`.

## Perguntas

**O Windows SmartScreen avisou sobre o arquivo.** Isso acontece com programas novos que não são assinados. Clique em *Mais informações* e depois em *Executar assim mesmo*. Se quiser, confira o SHA256 antes.

**Funciona com o Demon's Souls de PS3?** Ainda não. Esta versão é para o Remake de PS5. O PS3 está previsto para uma próxima versão.

**HP, MP e Stamina mudam junto com os atributos?** O app não mexe neles. O jogo ajusta ao carregar o personagem.

**Dá para adicionar, mover ou remover itens?** Ainda não. Está previsto para uma próxima versão.

**Por que o save precisa estar decifrado?** O save do PS5 vem criptografado pelo console. O DemonToolBox edita o conteúdo já decifrado, que você tira e devolve ao console com a ferramenta que já usa para isso.

---

<a id="english"></a>

## English

**DemonToolBox** is a **Demon's Souls** (Remake) save editor for **PS5** (decrypted save).

<p align="center">
  <img src="docs/telas-en/inventario.png" width="860" alt="Inventory">
</p>

- Opens the decrypted save folder (`SAVEDATA0PlayerProfile0` to `9`, or `sdimg_SAVEDATA0PlayerProfileN`, each with a `USR-DATA` file) and shows all 10 slots, like the game's *Load Game* menu.
- Edit your character: name, class, NG cycle, Souls, Demons killed and the 8 attributes (from the class minimum up to 99). Soul Level is recalculated automatically. Equipment, HP, MP, Stamina and Character Tendency are shown.
- Inventory and Stockpile Thomas with images, search and categories. Edit the quantity of consumables, materials and ammunition, and the durability of weapons and armor (with a repair button).
- Changes are highlighted with the previous value and can be undone until you save.
- Import several characters from another save into empty or existing slots. For an empty slot, the new profile is created when you save.
- Checksum recalculated and automatic backup before saving, and the written files are verified. The options folder (`SAVEDATA0OptionsProfile0`) and the `sce_sys` of existing profiles are never touched.
- Portuguese (Brazil) and English interface. Game names always stay in their original English.
- Automatic update notice when a new version is out.

| Saves | Character |
|---|---|
| <img src="docs/telas-en/saves.png" alt="Saves"> | <img src="docs/telas-en/personagem.png" alt="Character"> |

| Weapons | Import character |
|---|---|
| <img src="docs/telas-en/inventario-armas.png" alt="Weapons"> | <img src="docs/telas-en/importar.png" alt="Import character"> |

### How to use

1. Download `DemonToolBox.exe` from [Releases](https://github.com/ajcorrea/DemonToolBox/releases/latest).
2. Have your Demon's Souls save **already decrypted** (the folder with the `SAVEDATA0PlayerProfile` folders).
3. Click **Open save folder**, or drag the folder onto the window.
4. Pick your character and edit.
5. Click **Save**. The window lists every change, and **Keep a backup before saving** is checked by default.
6. Put the folders back on your console the same way you took them out. If you imported into an empty slot, bring the new folder too.

On first run the app downloads the **image pack** (~5 MB) to `%LOCALAPPDATA%\DemonToolBox`. After that, images work offline.

Requires Windows 10 (1903+) or Windows 11, 64-bit. Nothing to install: a single `.exe` using the .NET Framework 4.8 built into Windows.

PS3 saves are not supported yet. HP, MP and Stamina are not changed by the app; the game adjusts them on load.

Check the download with `Get-FileHash .\DemonToolBox.exe -Algorithm SHA256` and compare it with `SHA256SUMS.txt`.

---

<p align="center">
  ajcorrea · <a href="mailto:ajcorrea@gmail.com">ajcorrea@gmail.com</a><br>
  <sub>DemonToolBox is a fan-made tool and is not affiliated with FromSoftware, Bluepoint Games or Sony Interactive Entertainment. Demon's Souls is a trademark of Sony Interactive Entertainment.</sub>
</p>
