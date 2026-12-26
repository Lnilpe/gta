# SQL: автосалон и одежда
Примеры для тестовой копии БД, сервер остановлен. Сначала резервная копия. Выберите БД, импортированную из main.sql или mainconfig.sql соответственно. Примеры не запускались; по умолчанию ROLLBACK.
## Автосалон
В main.sql бизнес 62 имеет type=2 и продаёт Sultan. Новую модель сначала зарегистрируйте в VehicleData. Замените example_model на реальное имя модели, проверьте категорию.
```sql
SET @model = 'example_model';
START TRANSACTION;
SELECT id,type,products FROM businesses WHERE id=62 FOR UPDATE;
UPDATE businesses SET products=JSON_ARRAY_APPEND(products,'$',JSON_OBJECT('Price',150000,'Lefts',5,'Autosell',0,'Name',@model,'Ordered',FALSE))
WHERE id=62 AND type=2 AND JSON_VALID(products)
AND JSON_SEARCH(products,'one',@model,NULL,'$[*].Name') IS NULL;
SELECT ROW_COUNT();
SELECT products FROM businesses WHERE id=62;
ROLLBACK;
```
После проверки замените ROLLBACK на COMMIT. Не добавляйте строку в vehicles: это транспорт владельцев, а не ассортимент.
## Одежда
В БД mainconfig клонируйте проверенную запись, затем измените variation, cvariation, torso и textures под фактическую модель. Пример копирует существующую вещь для проверки каталога, не устанавливает новый DLC.
```sql
SET @source=2;
SET @new=900001;
START TRANSACTION;
INSERT INTO clothes_male_tops (id,variation,cvariation,torso,textures,similar,type,undershirt,undershirt_buttoned,undershirt_torso,undershirt_buttoned_torso,isClearLegs,category,price,donate)
SELECT @new,variation,cvariation,torso,textures,similar,type,undershirt,undershirt_buttoned,undershirt_torso,undershirt_buttoned_torso,isClearLegs,category,price,donate
FROM clothes_male_tops WHERE id=@source
AND (SELECT COUNT(*) FROM clothes_male_tops WHERE id=@source)=1
AND NOT EXISTS (SELECT 1 FROM clothes_male_tops WHERE id=@new);
SELECT ROW_COUNT();
SELECT * FROM clothes_male_tops WHERE id=@new;
ROLLBACK;
```
Проверьте уникальность ID и формат текстур. Цена одежды — процент базовой цены бизнеса. После изменения перезапустите сервер и синхронизируйте CEF.
