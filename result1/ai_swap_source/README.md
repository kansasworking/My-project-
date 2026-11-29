# Материал для замены машины через нейросеть (Kling / Runway)

Задача: тот же ролик, что в примере (снег, фон, занос, камера), но вместо BMW M5 — свой BMW 3 Series G20.

- shot1_drift.mp4 — 0–6,25 с, занос в снегу
- shot2_rear.mp4 — 6,25–9,9 с, уезд, вид сзади
- shot3_side.mp4 — 9,9–13 с, проезд боком
- music.m4a — музыка примера
- car_*.jpg — фото своей машины (сбоку, спереди, сзади, закат, ночь)

После генерации: склеить 3 плана, добавить чёрный кадр 0,375 с и концовку 3,67 с (затемнённый силуэт), музыку, холодный цвет, 1920×1080, 24 fps.

Запрос для нейросети:
Replace the car with a black BMW 3 Series G20 330i M Sport sedan, gloss black, yellow LED headlights, carbon front lip and rear spoiler, two-tone multi-spoke wheels. Keep the camera, snow, drift motion and lighting exactly the same.
