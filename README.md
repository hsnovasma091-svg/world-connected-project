# World Connected Project

Bu layihə qlobal internet istifadəçilərinin artımını dünya əhalisinin sayı ilə müqayisə etmək və qitələr üzrə əlavə təhlillər aparmaq üçün hazırlanmış [Jupyter Notebook (`world-connected-project-clean.ipynb`)](https://github.com/hsnovasma091-svg/world-connected-project/raw/refs/heads/main/world-connected-project-clean.ipynb) analizidir.

## Repozitoriyadakı Fayllar

* [`world-connected-project-clean.ipynb`](https://github.com/hsnovasma091-svg/world-connected-project/raw/refs/heads/main/world-connected-project-clean.ipynb) — Məlumatların yüklənməsi, birləşdirilməsi, faiz nisbətinin hesablanması, vizuallaşdırma və qitə üzrə genişləndirmə hissələrini əhatə edən əsas dəftərçə.
* `world-internet-users.csv` — 1990–2024-cü illər üzrə qlobal internet istifadəçilərinin sayı (`year`, `internet_users`).
* `historical-world-population.csv` — E.ə. 10,000-ci ildən etibarən tarixi dünya əhalisi göstəriciləri (`year`, `population`).
* `extension-internet-users-by-continent.csv` — Qitələr üzrə internet istifadəçilərinin sayı (`continent`, `year`, `internet_users`).
* `extension-historical-population-by-continent.csv` — Qitələr üzrə tarixi əhali göstəriciləri (`continent`, `year`, `population`).
* `README.txt` — Layihənin mövcud qeyd faylı.

## Analizdə Nələr Edilir?

1. **İnternet istifadəçilərinin artımı (`1990–2024`)**: `world-internet-users.csv` faylı oxunur və `query('internet_users > 100e6')` vasitəsilə istifadəçi sayının ilk dəfə **100 milyonu** keçdiyi il (**1997-ci il**, 120 milyon) müəyyən edilir.
2. **Əhali ilə birləşdirmə və təmizləmə**: `world-internet-users.csv` ilə `historical-world-population.csv` `year` sütunu üzrə `left` birləşdirilir (`merge`). `population` dəyəri olmayan illər (məsələn, 2023 və 2024) `dropna()` ilə çıxarılır və nəticədə **33** ortaq il qalır.
3. **Qoşulma faizinin hesablanması**: Hər il üzrə əhalinin hansı faizinin internetdən istifadə etdiyi hesablanır (`internet_users / population * 100`) və yuvarlaqlaşdırılır.
   * **1990**: **0.1%-dən az** (~0.06%, 3 milyon istifadəçi)
   * **2019**: Dünya əhalisinin yarısından çoxu ilk dəfə internetə qoşulur (`percent >= 50` sorğusu ilə **53.69%**, 4.194 milyard istifadəçi)
   * **2022**: Təxminən **66.07%** (~5.3 milyard istifadəçi)
4. **Qrafik və qitə üzrə genişləndirmə**: `matplotlib` ilə illər üzrə qoşulma faizi və **50%** səviyyə xətti çəkilir; ardınca `extension-historical-population-by-continent.csv` və `extension-internet-users-by-continent.csv` faylları oxunaraq qitələr üzrə əlavə analiz üçün əsas hazırlanır.

## İstifadə Qaydası

* **Google Colab-da**: Lazım olduqda `google.colab.files.upload()` blokunu aktivləşdirib `.csv` fayllarını yükləyin və xanaları ardıcıl işlədin.
* **Lokal mühitdə**: `pandas` və `matplotlib` kitabxanalarının quraşdırıldığından əmin olun və `world-connected-project-clean.ipynb` faylını açaraq xanaları icra edin.
