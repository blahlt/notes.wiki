1. **Eclipse** einame į **Window**->**Show View**->**Other...**, į paiešką įrašom **git repo** ir pasirenkam **Git Repositories**

2. 

    a. Jei nėra nuklonuotos repositorijos tai **Git Repositories** lange spaudžiame **Clone a Git repository**, įvedam **URI:** (pvz.: https://github.com/blahlt/source.git), spaudžiam **Next >**, pasirenkam šaką (angl. branch) (dažniausiai master), spaudžiam **Next >**, nurodom **Directory:** (pvz.: C:\Users\win7\git\source) ir spaudžiam **Finish**

    b. Jei yra nuklonuota repositorija tai **Git Repositories** lange spaudžiame **Add an existing local Git repository**, nurodom **Directory:** (pvz.: C:\Users\win7\git), uždedam varnelę ties reikalinga repositorija (pvz.: C:\Users\win7\git\source\.git) ir spaudžiam **Finish**

3. Norint pridėti projektą spaudžiam dešinį ant **Working Tree** ir pasirenkam **Import Projects...**

4. 

    a. Jei projektą jau turim tai pasirenkam **Import existing Eclipse project**, spaudžiam **Next >**, uždedam varnelę ant projekto ir **Finish**

    b. Jei norim pridėti naują projektą, tai pasirenkam **Import using the New Project wizard** ir kuriame kaip paprastą projektą (SVARBU: reikia nurodyti **Location:** tą kurioje yra lokali repositoriją kartu nurodant ir projekto katalogą, pvz.: **C:\Users\win7\git\source\arm\proj\stm32f103c8t6\000EclipseTestProject**, kur **000EclipseTestProject** yra projekto katalogas ir pavadinimas)