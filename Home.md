ประเทศที่ใช้ภาษาอังกฤษอย่างเป็นทางการ

SELECT country.Name FROM countrylanguage INNER JOIN country ON countrylanguage.CountryCode = country.Code WHERE Language = 'English' AND IsOfficial = 1
