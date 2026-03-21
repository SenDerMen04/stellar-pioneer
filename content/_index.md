---
title: "Home"
date: 2023-10-24
type: landing
design:
  spacing: "3rem" # уменьшаем большие отступы
sections:
  - block: hero
    content:
      title: Моделирование гидродинамических процессов
      text: Исследуем решеточные газы (LGA) и метод решеточных уравнений Больцмана (LBE)
      primary_action:
        text: Перейти к документации
        url: /docs/
        icon: rocket-launch
    design:
      spacing:
        padding: [1rem,0,1rem,0]
        margin: [0,0,0,0]
      css_class: ""
      background:
        color: ""
        image:
          filename: "assets/media/hero-image.png"
          filters:
            brightness: 0.5
  - block: features
    id: features
    content:
      title: Основные темы
      items:
        - name: Решеточные газы (LGA)
          icon: sparkles
          description: Моделирование жидкости как ансамбля частиц.
        - name: Метод Больцмана (LBE)
          icon: bolt
          description: Функции распределения вместо булевых частиц для снижения шума.
---