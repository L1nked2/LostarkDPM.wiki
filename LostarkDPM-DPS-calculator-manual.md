# Stand-alone Application for DPS calculator of LostarkDPM

Compatible with Windows.  
Provides calculation for custom Relic Set, Combat Stats and Engravings.  
Report any issues or typos on LostarkDPM discord channel  
https://discord.gg/jr6YGMauKq  


## Notes
1. To avoid virus/malware issues, please download executables only from given link below. THIS APPLICATION WILL NOT BE LIABLE FOR ANY LOSS OR DAMAGE.
2. For specific classes that cooldown reduction affects skill policy, calculation result can be wrong. Expected class types are Surge, Shock Training, Igniter, Deathblow. We recommend to calculate under low swiftness(<=600) for these classes.

## How to use
### Step1: Download latest executable from /release
Link: https://github.com/L1nked2/LostarkDPM/releases
![화면 캡처 2022-11-13 070643](https://user-images.githubusercontent.com/59816859/201496411-f55233f1-5564-465b-b9f2-ef7026fd3b5f.png)  
Download LostarkDPM.exe from assets of latest post.

### Step2: Grant application to run
![67589868-d2112600-f759-11e9-92f1-aa86b77c6597](https://user-images.githubusercontent.com/59816859/201496495-bfd173e5-deca-4d93-94c7-4abe9f95b882.png)  
This message may occurs when you trying to run the executables downloaded.  
If you want to run, click **More info - Run anyway**

### Step3: Change language
![화면 캡처 2022-11-13 071949](https://user-images.githubusercontent.com/59816859/201496751-46ad114a-bf99-44e9-b6f7-31d331c44743.png)  
The application includes DOS window and UI window. DOS window is for calculation and UI window is for submitting setting.  
Click Eng to change language to English. Currently KR, EN is supported.

### Step4: Fill the form
![화면 캡처 2022-11-13 072653](https://user-images.githubusercontent.com/59816859/201496959-b77d9736-6784-4571-a648-fb3f0b994249.png)  
Choose the target class and other fields will be enabled.  
Skill Settings and policy is pre-defined for selected class.  
Legendary avatar and lv10 jewels are applied as default.
* Artifact is Relic Set. Set upgrades are written as lv1~lv3.
* Upgrades is Honing Level(Brelshaza Item). Due to expedition bonuses, the calculator's result is not exact value. We recommend to fix lv25 and compare with other results.
* Stats are combat stats. Input stat sum of **accessories only** (not the stats on your character info). Neckless(500/500), earrings(300/300), rings(200/200), bracelet(100/100) so total 2200pt. Actual stat that are submitted to calculator follows formula below.
> Actual stat = (50 + input stat) * 1.1 (pet buff 10% , only for highest stat)  
> 
The constant 50 stands for default stats from expedition bonus. If stats are competing, pet buff priority is specialization > crit > swiftness.
* Engravings includes engravings and some options such as Hell(Inferno in NA?, additional damage is 0), card, synergies, yearning set effect from supporter. Be careful to choose correct class engravings, or error may occurred.

### Step5: Run simulation
Click OK if you're done. The UI window disappears and simulation starts to calculate DPS on DOS window. It may take a while.

### Step6: Check result
![화면 캡처 2022-11-13 075306](https://user-images.githubusercontent.com/59816859/201497690-d78c3eda-98ec-4353-b7ec-1102f86624bd.png)  
When finished, DOS window show some statistics such as total damage and delay for each skill but skill names are currently KR only(translation is in progress)  
![화면 캡처 2022-11-13 075619](https://user-images.githubusercontent.com/59816859/201497755-90287c86-b915-412f-9cb7-2e9af599593b.png)  
You can check DPS (for infinite time) and instantaneous DPS for 6, 8, 10s. Awakening skill is not included in 6s and 8s DPS.  




