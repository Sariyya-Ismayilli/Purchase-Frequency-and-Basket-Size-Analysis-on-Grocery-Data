# Ərzaq datasında alış tezliyi və səbət ölçüsü analizi

## 1. Layihənin məqsədi

Səbət ölçüsünü, alış tezliyini və məhsul populyarlığını hesablayaraq müştərilərin alış davranışını öyrənmək.

## 2. Data Overview

- **Data adı:** Groceries (CSV faylı)
- **Sətir sayı:** 38765
- **Sütun sayı:** 3
- **Sütunlar:**
  - `Member_number`: müştərinin nömrəsi
  - `Date`: alış tarixi
  - `itemDescription`: alınan məhsulun adı
- Datada hər sətir bir müştərinin aldığı bir məhsulu göstərir.

## 3. İstifadə olunan kitabxanalar

- **pandas:** datanı yükləmək, təmizləmək və qruplaşdırmaq
- **numpy:** müştəriləri tezlik seqmentlərinə bölmək
- **matplotlib və seaborn:** nəticələri vizuallaşdırmaq
- **itertools (combinations):** məhsul cütlərini yaratmaq

## 4. Data Inspection

Data `read_csv` funksiyası ilə DataFrame-ə yükləndi və aşağıdakılar yoxlanıldı:

- `shape`: sətir və sütun sayı (38765 × 3)
- `head`: ilk sətirlər və datanın quruluşu
- `isnull`: boş dəyərlər
- data tipləri: sütunların tipi

## 5. Data Cleaning

- Datada boş dəyər tapılmadı.
- `Date` sütununun object tipində olduğu aşkarlandı.
- Sütun `to_datetime` funksiyası və `dayfirst=True` parametri ilə datetime tipinə çevrildi. Bu parametr tarixin gün-ay-il kimi oxunmasını təmin edir.

## 6. Metodologiya və nəticələr

### 6.1. Unikal saylar

- Unikal müştəri sayı: **3898**
- Unikal məhsul sayı: **167**

### 6.2. Səbətlərin qurulması

- Səbət `Member_number` və `Date` kombinasiyası kimi təyin edildi, yəni bir müştərinin bir gündə aldığı bütün məhsullar bir səbət sayıldı.
- Bu iki sütuna görə qruplaşdırma aparılaraq hər səbətdəki məhsul sayı (basket size) hesablandı.
- Nəticədə **14963** unikal səbət alındı.
- Ən böyük səbətdə **11 məhsul** var: müştəri 1780, 12.07.2015.
- Qeyd: tapşırıqda 9835 səbət göstərilib, datadakı unikal kombinasiya sayı isə 14963-dür.

### 6.3. Alış tezliyi

- Hər müştərinin neçə fərqli gündə alış-veriş etdiyi basket cədvəli əsasında hesablandı.
- `numpy.select` funksiyasında conditions və choices yazılaraq müştərilər 4 seqmentə bölündü: 1 gəliş, 2–5 gəliş, 6–10 gəliş, 11 və daha çox gəliş.
- Ən böyük seqment **2–5 gəliş**dir: **2819 müştəri**.
- Ən kiçik göstəricilərdən biri **11+** seqmentidir: cəmi **5 müştəri** (məsələn, 2271, 4338, 3737).

### 6.4. Ən populyar məhsullar

Hər məhsulun datada neçə dəfə təkrarlandığı sayıldı, ilk 20 məhsul seçildi və sütunlar `Product` və `Purchase_Count` adlandırıldı. İlk 5 məhsul:

| Məhsul | Alış sayı |
|---|---|
| whole milk | 2502 |
| other vegetables | 1898 |
| rolls/buns | 1716 |
| soda | 1514 |
| yogurt | 1334 |

### 6.5. Həftənin günləri üzrə tranzaksiyalar

- `day_name` funksiyası ilə basket cədvəlində həftənin günü sütunu yaradıldı.
- Hər günə düşən səbət (tranzaksiya) sayı hesablandı və sütunlar Days və Transaction Count adlandırıldı.
- Ən çox tranzaksiya **Thursday** günündədir: **2188**.Ən az Monday: **2067**

### 6.6. Həftənin günləri üzrə orta səbət ölçüsü

- Basket size həftənin gününə görə qruplaşdırılıb ortalaması tapıldı.
- Ən yüksək orta səbət ölçüsü **Wednesday** günündədir: **təxminən 2.61**.Ən az Thursday: **təxminən 2.56**

## 7. Vizuallaşdırma

1. **Basket Size Distribution:** səbət ölçüsünün histogramı
2. **Top 20 Products:** ən çox alınan 20 məhsulun bar chart-ı
3. **Customer Frequency Segments:** seqmentlər üzrə müştəri sayının bar chart-ı
4. **Avg Basket Size by Weekday:** həftənin günləri üzrə orta səbət ölçüsünün bar chart-ı

## 8. Bonus analizlər

### 8.1. Birlikdə alınan məhsullar

- Hər səbətin məhsulları `groupby` və `apply(list)` ilə list kimi toplandı.
- `set` ilə səbət daxilindəki təkrarlar silindi, `sorted` ilə məhsullar sıralandı.
- `combinations` ilə hər səbətdən bütün mümkün cütlər yaradıldı və bir listə yığıldı.
- List `pd.Series`-ə çevrilib `value_counts` ilə sayıldı.
- Ən çox birlikdə alınan cüt: **other vegetables + whole milk** (**222 səbət**).

### 8.2. Top 10 müştəri və aylıq alış tezliyi

- Basket cədvəlində ən çox təkrarlanan, yəni ən çox səbəti olan 10 müştəri `value_counts` ilə tapıldı.
- `isin` ilə yalnız bu müştərilərin sətirləri `top_10_customers` cədvəlinə götürüldü.
- `Date` sütunundan il-ay göstəricisi olan `Month` sütunu yaradıldı.
- Müştəri və ay üzrə gəliş sayını göstərən pivot cədvəl quruldu.
- Pivot cədvəl əsasında hər müştəri üçün ayrıca xətt olan line chart çəkildi.

## 9. Business Insights

1. *Əsas məhsulların stoku.* whole milk (2502), other vegetables (1898) və rolls/buns (1716) ən çox alınan məhsullardır. Bu məhsulların tükənməməsi üçün stok gündəlik izlənməli və ehtiyat saxlanılmalıdır.

2. *Birgə satış imkanı.* other vegetables və whole milk ən çox birlikdə alınan cütdür (222 səbət). Mağazada bu iki bölmə arasında rahat keçid yaradıla və yol üzərinə tamamlayıcı məhsullar yerləşdirilə bilər.

3. *Həftəlik planlaşdırma.* Ən çox tranzaksiya Thursday günündədir (2188). Rəflər bu gündən əvvəl doldurulmalı, kassada isə kifayət qədər işçi olmalıdır.

4. *Müştərilərin geri qaytarılması.* 3898 müştəridən 2819-u (təxminən 72%) cəmi 2–5 dəfə alış-veriş edib. Loyallıq kartı və təkrar gəlişə görə endirim onların daha tez-tez gəlməsinə kömək edə bilər.


## 10. Conclusion

Bu işdə ərzaq datası təmizləndi, səbətlər quruldu və alış tezliyi, məhsul populyarlığı və həftənin günləri üzrə davranış analiz edildi. Nəticələr göstərdi ki, ən çox alınan məhsul whole milk, ən yüklü gün Thursday-dir və müştərilərin əksəriyyəti 2–5 dəfə alış-veriş edib. Bu məlumatlar stokun planlaşdırılmasında, mağaza düzülüşündə və müştəri loyallığının artırılmasında istifadə oluna bilər.