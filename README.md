# PandaPickCube: эксперименты с параметрами обучения

Результаты обучения политики PPO (RSL-RL) для задачи PandaPickCube из MuJoCo Playground.
В каждом эксперименте относительно baseline меняется ровно один параметр.

Отчёт: [results_2att_report.md](results_2att_report.md). Исходные заметки: [results_2att.txt](results_2att.txt).

## Структура

| Папка | Изменение |
|---|---|
| `baseline/` | — |
| `max_iters_500/` | 500 итераций вместо 1000 |
| `box_target_strong/` | `box_target = 40.0` |
| `qpos_strong/` | `robot_target_qpos = 30.0` |
| `gripper_box_zero/` | `gripper_box = 0.0` |

В каждой папке:
- `config.json` — конфиг обучения;
- `events.out.tfevents.*` — логи TensorBoard;
- `*.mp4` — видео инференса;
- чекпоинты `model_50.pt`, `model_500.pt`, `model_1000.pt` (для `max_iters_500`: 50, 250, 499).

## Просмотр

```bash
tensorboard --logdir . --bind_all
```
