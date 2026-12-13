# HR Analitika — Power BI

İşçi dinamikasını, təlim fəaliyyətini və dəyərləndirmə nəticələrini izləyən Power BI hesabatı.

> **Qeyd:** Bu layihədə istifadə olunan bütün məlumat süni yaradılıb. Adlar, FİN kodları, maaş və tarixlər real deyil.

## Məqsəd
Bu hesabat HR üzrə əsas qərarlara dəstək olmaq üçün qurulub: işçi sayının dinamikası, təlim saatı və büdcənin icrası, dəyərləndirmə nəticələri və işçi profilinin departament üzrə müqayisəsi.

## Hesabatın cavab verdiyi suallar
- Dövr ərzində neçə yeni işçi işə girib, neçə işçi çıxıb və neçə işçi mövcuddur?
- Hansı departamentlərdə işçi sayı necə dəyişir?
- Təlim planının saat hədəfi və büdcə hədəfi nə dərəcədə icra olunub?
- İşçilərin orta dəyərləndirmə balı və orta yaşı necədir?
- Əmək haqqı və yaş göstəriciləri dövrə görə necə dəyişir?

## Səhifələr
1. **Giriş:** əsas göstəricilər və naviqasiya
2. **Ümumi analiz:** işçi sayı, yaş, cins, işə giriş və çıxma dinamikası
3. **Departament:** departamentlər üzrə müqayisə
4. **Təlim analizi:** təlim saatı və xərcin hədəfə nisbəti

## Data modeli
- **Cədvəllər:** İşçi məlumatları, İşçi Təlimləri, İşçi Dəyərləndirməsi, İşçi əmək haqqı, Təlim Hədəf Tarixi, Date
- **Date** cədvəli mərkəzdədir və fakt cədvəllərinə tarix üzrə bağlanır.
- **İşə giriş tarixi** ilə əlaqə aktivdir.
- **İşdən çıxma tarixi** ilə əlaqə kəsikdir (inactive), lazım olduqda `USERELATIONSHIP` ilə çağırılır.
- İşdən çıxma tarixi yalnız çıxmış işçilərdə doldurulur, buna görə boş dəyərlər "hələ işləyir" mənasını verir.

## Əsas ölçülər (DAX)
- **Yeni işçi sayı:** seçilmiş dövrdə işə girən işçilər
- **Çıxmış işçi sayı:** seçilmiş dövrdə işdən çıxan işçilər
- **Mövcud işçi sayı:** dövrün son tarixinə görə işləyən işçilər
- **Ortalama dəyərləndirmə balı:** dəyərləndirmə balının orta qiyməti
- **Son əmək haqqı:** hər işçinin ən son tarixli maaşı
- **Yaş ortalaması:** dövrün son tarixinə görə işləyən işçilərin orta yaşı
- **Təlim saat effektivliyi %:** təlim saatının saat hədəfinə nisbəti
- **Təlim xərclərinin reallaşma %:** təlim dəyərinin büdcə hədəfinə nisbəti

## Ekran görüntüləri
![Giriş](01_giris.png)
![Ümumi analiz](02_umumi_analiz.png)
![Departament](03_departament.png)
![Təlim analizi](04_telim_analizi.png)
![Data modeli](05_model.png)

## Fayllar
- `HR_Analitika_demo.pbix`: süni datalı hesabat

## Texnologiyalar
Power BI Desktop, DAX, Power Query, data modeling
