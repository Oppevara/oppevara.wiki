## Veebiserver ja andmebaas

* OS - ükskõik mis Linux
* Apache httpd - versioon 2.4.x (soovitatav, võib olla ka veidike vanem)
* PHP - versioon 7.x (7.0.x on hetkel kasutusel)
* MySQL - 5.7.x (või mõni samaväärne; näiteks: MariaDB; nõutud on utf8mb4 + pikemat sorti indeksite tugi; vanematel versioonidel on need kas puudu või poolikud)

 PHP lisamoodulid (kõik on Drupal'i dokumentatsiooni järgi https://www.drupal.org/docs/7/system-requirements/drupal-7-php-requirements#extensions):
* date
* dom
* Item 1
* Item 2
* Item 3
    * Item 3a
    * Item 3b
    * Item 3c
* filter
   - gd
   - hash
   - json
   * pcre
   * pdo
   * session
   * SimpleXML
   * SPL
   * xml

Drupal 7 (moodulid):
   * Drupal core 7.57
   * Administration menu 7.x-3.0-rc5
   * Chaos tool suite (ctools) 7.x-1.14
   * Complete profile 7.x-1.0-rc1
   * Flood Unblock 7.x-1.5
   * H5P - Create and Share Rich Content and Applications 7.x-1.34
   * Override Node Options 7.x-1.13
   * Simple hierarchical select 7.x-1.7
   * Taxonomy CSV import/export 7.x-5.10
     - Lokaalsed muudatused PHP 7.x versiooniga toimimiseks
   * Taxonomy menu block 7.x-1.4
   * Views 7.x-3.18
   * Oppevara moodulid
     - https://github.com/Oppevara)

NB! Mõnel moodulil on ka alammooduleid, mis kuuluvad tema koosseisu

Drupal 7 (teemad):
  * Mobile Responsive Theme 7.x-1.0
    - Omab lokaalseid muudatusi, HTTPS'i kontekstis toimimiseks