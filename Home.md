# Увод у реализацију пројектног задатка 
##  Основна шема за функционалност микроконтролера

<p align="justify"> Израда пројектног задатка базирана је на употреби микроконтролера PIC24FJ64GA702. У наставку је изнесен осврт на основну шему која је неопходна за његов исправан рад приликом реализације пројектног задатка, уз додатне функционалности које ће бити анализиране, као и реализација појединих сегмената у Кикеду. Додатно, пројектним задатком дефинисано је и кориштење напона напајања од 12 V те вањског кристала кварца са фреквенцијом од 8 MHz.

Према  _datasheet_-у компаније _Microchip_, a фамилије PIC24 неки од основних захтјева прије даљег рада са поменутим микроконтролером односе се на одговарајуће повезивање пинова микроконтролера:

<br />
<p align="center">
<img width="414x627" alt="Screenshot 2022-12-26 144223" src="https://user-images.githubusercontent.com/116280871/209555877-84251214-d142-45c4-b445-f023856cf001.png">
<p align="center"> Слика 1. Минимално препоручена повезивања 
</p>
<br />

<p align="justify"> На слици 1 тако је приказана шема микроконтролера са елементима који увијек треба да су повезани на микроконтролер. Пин Master Clear  одговоран је за ресет као и програмирање и дебаговање те се на њега доводи висок логички ниво, а зависно од тога која је циљана функционалност повезује се у комбинацији са додатним компонентама. У циљу повећавања отпорности од утицаја наглих промјена напона, а самим тим избјегавања лажног ресета усљед пада напона препоручено је повезивање као на слици 1. С обзиром на то да је пројектним задатком дефинисано да ће се уређај напајати напоном од 12 V, на  поменутом пину неопходно је омогућити снижавање напона са 12 V на 3.3 V због чега је, како ће то бити  анализирано у наставку, неопходно  поставити снижавач напона па се као  за један од начина  рјешавања овог проблема користи DC-DC претварач или Buck конвертор. 

<p align="justify"> Исто тако, на сваки пар пинова за напајање (међу њима и пиновима за рад са аналогним модулима) потребно је довести decoupling кондензаторе за које је наведена препоручена вриједност од 0.1 uF. За стабилизацију излазног напона регулатора напона на пину VCAP поставља се кондензатор од 10 uF који је другим крајем везан за масу. </p>


## DC-DC конвертор 
<p align="justify">Након претходно описане структуре, те начина повезивања било је потребно структруно измијенити поменуту шему, те је прилагодити захтјевима корисника.
Један од основних услова је тај да је на улазу извор напајања 12 V.

<p align="justify">Кориштење интегрисаног кола из фамилије LMххх је неизбјежно, јер за минималну цијену добијамо јако велику ефикасност у раду и то представља један од основних разлога зашто смо се одлучили за ово електрично коло.

<p align="justify">Наиме, LM317 представља подесиви терминални стабилизатор уз могућност промјене излазног напона, што даље значи да се може његово кориштење може пропагирати и у остатку електричне шеме уз мале корекција, док се задржава иста ефикасност. Тротерминални стабилизатор, у чију групу спада и онај који ми користимо, имају веома мале губитке, те имају веома малу разлику између улазног и излазног напона. Захваљујући томе максималан фактор корисног дејства је велики и може да достигне вриједност од 80%.




## Корачни мотор
<p class=MsoNormal><span lang=BS-CYRL-BA style='mso-bidi-font-family:Calibri;
mso-bidi-theme-font:minor-latin;mso-ansi-language:BS-CYRL-BA'>Модел корачног
мотора који се користи је </span><strong><span style='font-family:"Calibri",sans-serif;
mso-ascii-theme-font:minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-theme-font:
minor-latin;color:#303030;background:white;font-weight:normal'>28-BYJ48</span></strong><strong><span
lang=BS-CYRL-BA style='font-family:"Calibri",sans-serif;mso-ascii-theme-font:
minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-theme-font:minor-latin;
color:#303030;background:white;mso-ansi-language:BS-CYRL-BA;font-weight:normal'>.
Карактеристике овог корачног мотора су сљедеће: <o:p></o:p></span></strong></p>

<p class=MsoNormal><strong><span lang=BS-CYRL-BA style='font-family:"Calibri",sans-serif;
mso-ascii-theme-font:minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-theme-font:
minor-latin;color:#303030;background:white;mso-ansi-language:BS-CYRL-BA;
font-weight:normal'>- Напон напајања: 12 </span></strong><strong><span
style='font-family:"Calibri",sans-serif;mso-ascii-theme-font:minor-latin;
mso-hansi-theme-font:minor-latin;mso-bidi-theme-font:minor-latin;color:#303030;
background:white;font-weight:normal'>V<o:p></o:p></span></strong></p>

<p class=MsoNormal><strong><span lang=BS-CYRL-BA style='font-family:"Calibri",sans-serif;
mso-ascii-theme-font:minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-theme-font:
minor-latin;color:#303030;background:white;mso-ansi-language:BS-CYRL-BA;
font-weight:normal'>- Број корака да би направио пун круг износи 2048 или 4096
полукорака<o:p></o:p></span></strong></p>

<p class=MsoNormal><strong><span lang=BS-CYRL-BA style='font-family:"Calibri",sans-serif;
mso-ascii-theme-font:minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-theme-font:
minor-latin;color:#303030;background:white;mso-ansi-language:BS-CYRL-BA;
font-weight:normal'>- Stride Angle: 5.625°/64<o:p></o:p></span></strong></p>

<p class=MsoNormal><span lang=BS-CYRL-BA style='mso-bidi-font-family:Calibri;
mso-bidi-theme-font:minor-latin;mso-ansi-language:BS-CYRL-BA'>- Отпорност 50 Ω<o:p></o:p></span></p>


<br />
<p align="center">
<img width="414x627" alt="Шема корачног мотора" src="https://user-images.githubusercontent.com/59769533/209846965-09cbc0ab-56e6-4983-8cf3-edcc776dba40.png">
<p align="center"> Слика 1 
</p>
<br />

На слици 1 се види да овај корачни мотор има 5 улаза, од којих је 1 за напајање.
Остали улази служе за намагнетисање индуктора и самим тим ротирање мотора.

Жица | Корак   1 | Корак   2 | Корак   3 | Корак   4
-- | -- | -- | -- | --
Плава | 0 | 1 | 1 | 1
Роза | 1 | 0 | 1 | 1
Жута | 1 | 1 | 0 | 1
Наранџаста | 1 | 1 | 1 | 0

<p class=MsoNormal align=center style='text-align:center'><span
lang=BS-CYRL-BA style='mso-ansi-language:BS-CYRL-BA'>Табела 1<o:p></o:p></span></p>

На табели 1 је приказано како да се корачни мотор заротира за један корак (од укупних 2048), у смијеру казаљке на сату.

Жица | Корак   1 | Корак   2 | Корак   3 | Корак   4 | Корак   5 | Корак   6 | Корак   7 | Корак   8
-- | -- | -- | -- | -- | -- | -- | -- | --
Плава | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 0
Роза | 1 | 0 | 0 | 0 | 1 | 1 | 1 | 1
Жута | 1 | 1 | 1 | 0 | 0 | 0 | 1 | 1
Наранџаста | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0
<p class=MsoNormal align=center style='text-align:center'><span
lang=BS-CYRL-BA style='mso-ansi-language:BS-CYRL-BA'>Табела 2<o:p></o:p></span></p>

На табели 2 су приказани полукораци.

<p align="justify">Корачни мотори вуку велику струју (240mA по жици која служи за намагнетисање индуктора при напајању од 12V) па се никада директно не
спаја на микроконтролер. Уобичајено се корити коло ULN2003који представља струјни драјвер и преко њега се мотори спајају на микроконтролер.

<p align="justify">У нашем случају потребно је спојити 6 корачних мотора на микроконтролер. Поред ULN2003 кориштени су и леч кола (модел који је кориштен је SN74L575DR), како би корачни мотори остали у задатој позицији (односно, да би одговарајући индуктори остали намагнетисати и самим тим се позиција корачног мотора не би мијењала). Да би се спојили свих 6 корачних мотора на микроконтролер, било би потребно 35 слободних пинова на микроконтролеру. Кориштен је метод мултиплексирања да би се број пинова редуковао на 8 и уколико се жели управљати одговарајућим корачним мотором, одговарајуће леч коло се омогући. Одговарајуће леч коло се селектује помоћу декодера. Одговарајућа шема се налази у наставку.

<br />
<p align="center">
<img alt="Леч кола и ULN2003" src="https://user-images.githubusercontent.com/59769533/209848905-ac011a2e-27b5-44fc-bbd9-0d65d7b9e120.png">
<p align="center"> Слика 2: Леч кола и ULN2003 
</p>
<br />

<br />
<p align="center">
<img width="414x627" alt="Декодер за селектовање леч кола" src="https://user-images.githubusercontent.com/59769533/209848988-4e9bc7a8-d48d-4dea-9f43-3b16e78e2746.png">
<p align="center"> Слика 3: Декодер за селектовање леч кола
</p>
<br />


