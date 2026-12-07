# ForgePact — Forever

An addon for World of Warcraft Forever that helps you find a player who can craft an item and arrange the commission with them.

> **Early test version (0.4.0).** Most features have not yet been tried in game. Expect rough edges, and please report what you find.

## What it does

- **Find a crafter:** search for an item and see which players running the addon can craft it.
- **Crafter profile:** publish your professions and learned recipes so other players can find you, and pause or remove the profile at any time.
- **Orders:** agree on an order with a crafter and keep track of it.
- **Payment check:** before you pay a COD (cash on delivery) mail, compare the amount with what you agreed.

## Install

1. Download **ForgePact-Forever.zip** from the [Releases](../../releases) page.
2. Extract it into `World of Warcraft\_forever_\Interface\AddOns\`.
   You should end up with `...\Interface\AddOns\ForgePact\ForgePact.toc`. Do not rename the `ForgePact` folder, or the game will not load it.
3. Start the game, or type `/reload` if it is already running. In the addon list it appears as **ForgePact - Forever**.

### Coming from the old "Wowmazon" test version

The game stores saved data under the addon's folder name, so ForgePact starts empty unless you copy the old files. With the game **closed**:

1. In `World of Warcraft\_forever_\WTF\Account\<ACCOUNT>\SavedVariables\`, copy `Wowmazon.lua` to `ForgePact.lua`.
2. For each character, in `WTF\Account\<ACCOUNT>\<Realm>\<Character>\SavedVariables\`, copy `Wowmazon.lua` to `ForgePact.lua`.
3. Delete the old `Interface\AddOns\Wowmazon` folder.

## Use

- `/forgepact` (or the short `/wzm`) opens the window. You can also use the anvil button on the minimap.
- `/wzm guide` opens a short guide.
- `/wzm help` lists all commands.
- To publish your recipes, open your profession window once, then go to **My Profile** in the addon.

## Good to know

- The addon never pays a COD or sends mail by itself: you always confirm.
- The payment check only compares numbers. It is **not** insurance or escrow: always check the mail before paying.
- Other players see only your profile (professions and the recipes you publish), not your whole recipe list.

## Italiano

Addon per World of Warcraft Forever: trova un giocatore che sa creare un oggetto e organizza l'ordine con lui.

1. Scarica **ForgePact-Forever.zip** da [Releases](../../releases).
2. Estrailo in `World of Warcraft\_forever_\Interface\AddOns\`: deve risultare `...\AddOns\ForgePact\ForgePact.toc`. Non rinominare la cartella.
3. In gioco scrivi `/forgepact` (o `/wzm`), oppure usa il pulsante con l'incudine sulla minimappa.

**Se avevi la vecchia versione di prova "Wowmazon":** a gioco chiuso, in `WTF\Account\<ACCOUNT>\SavedVariables\` e in ogni `WTF\Account\<ACCOUNT>\<Reame>\<Personaggio>\SavedVariables\` copia `Wowmazon.lua` come `ForgePact.lua`, poi cancella la cartella `Interface\AddOns\Wowmazon`. Altrimenti ForgePact parte senza profilo e ordini salvati.

È una versione di prova: molte funzioni non sono ancora state provate in gioco. Il controllo del pagamento confronta solo le cifre: non è un'assicurazione né una garanzia.
