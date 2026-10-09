<details>
<summary><b>I updated my card data from Card Indexes page but the translation is missing?</b></summary>
<br>
There are 2 possible cause:

- Card data has older cache saved. You can clear this stale cache from: **Settings > Scroll down to advanced settings > Official fallbacks purge (For your detecting language)**

- EncoreDecks (where I get the translation from) does not have the translation yet. If you see that they do have the translation, then you have the older cache saved, clear with the above method.

</details>

<details>
<summary><b>How do I update my WSDeckImporter?</b></summary>
<br>
check [[Updating]]

</details>

<details>
<summary><b>What kind of image can I use?</b></summary>
<br>
Most decklist photos and screenshots posted on X should work without any issue. The card identifier model is specifically trained to handle heavy occlusion, glare, and holo foil patterns.
</details>

<details>
<summary><b>I downloaded the card data but it still says the card data is missing from EncoreDecks!</b></summary>
<br>
If you tried to detect card without downloading the card data first, the program would have gotten the card data from the official weiss schwarz website and not encore decks<br><br>
  
You should go into settings > Advanced settings > Purge Fallbacks<br><br>
  
Then the next time you search that card, it should load from EncoreDecks properly.
</details>

<details>
<summary><b>Does it work without internet?</b></summary>
<br>
Yes and no. If you have downloaded the faiss index, cards index, the cards will be correctly identified but cards images and some cards that were missing from the encore decks api would be shown as "no data" on the gallery.
</details>

<details>
<summary><b>What if a card is missing from encore decks?</b></summary>
<br>
The app automatically checks a second, official weiss schwarz cards list. But the cards text will be in its original japanese language.
</details>

<details>
<summary><b>Which platforms are supported?</b></summary>
<br>
Windows for official support but it can also be manually built and ran on mac as well.
</details>

<details>
<summary><b>Is this an official Weiss Schwarz product?</b></summary>
<br>
No. This is an independent, non-commercial project made by fan. It is not affiliated with or endorsed by Bushiroad.
</details>