## corporate identity
Ik heb een root gemaakt met daar in kleuren en fonts.
```
:root{
    /* ===== Colors ===== */
    --body-color: #E4E9F7;
    --sidebar-color: #FFF;
    --Oba-main-color: #FF0000;
    --main-color-light: #fafaff;
    --toggle-color: #DDD;
    --text-color-light: #020024;
    --text-color-dark:var(--main-color-light)

    /* ====== Transition ====== */
    --tran-03: all 0.2s ease;   
    --tran-03: all 0.3s ease;
    --tran-04: all 0.3s ease;
    --tran-05: all 0.3s ease;
    
    /* buttons */
    --btn-main:#000;
    --hover-btn-main:#414141;
    --btn-secundair:#fff; 
    --hover-btn-secundair:#f1f1f1;
    --btn-special:#eb0505;
    --hover-btn-scpecial:#cd0404;

    /* Font-size */
    --title-h1-large:40;
    --title-h1-medium:30;
    --title-h1-small:20;

     /* font */
     --primary-font:"Avenir-roman", "Montserrat", "Poppins", sans-serif;
}
```
## Search bar

In de code hieronder maak ik de zoekbar met knop. Ik maak gebruik van een form met een input en voor er naast een button.
Door een duidelijke tekst in de placeholder is het voor de gebruiker ook duidelijk wat je precies kan zoeken. Het pijltje dat ik gebruik bij de zoek knop hoort heb ik toegepast vanuit de styleguide en hoort bij de huisstijl. 
```
  <section class="section1">
            <form action="">
                <input class="input-search" type="text" placeholder="Vind hier je boek" name="search">
                <button type="submit" class="search-button">Zoek▶</button>
            </form>
        </section>
```