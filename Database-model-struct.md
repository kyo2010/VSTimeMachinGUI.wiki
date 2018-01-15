### VS_USERS (Глобальный список гонщиков)
[ID] ID <br/>
[VSID] INTEGER  - Transponder code <br/>
[VS_NAME] Имя гонщика <br/>
[VS_SOUND_EFFECT] включить озвучку <br/>
[VS_NAME_UPPER] имя гонщика в верхнем регистре - так как не нашел как русские буквы в mySql переводить в верхний регистр <br/>

### VS_RACE (список гонок)
[RACE_ID] ID <br/>
[RACE_NAME] Имя <br/>
[RACE_DATE] TIMESTAMP <br/>
[COUNT_OF_LAPS] INTEGER  <br/>
[MIN_LAP_TIME] INTEGER <br/>
[IS_ACTIVE] INTEGER <br/>
[CHANNEL1] TEXT   <br/>
[CHANNEL2] TEXT   <br/>
[CHANNEL3] TEXT   <br/>
[CHANNEL4] TEXT   <br/>

### VS_REGISTRATION (список гонщиков на гонку, гонщика можно выбрать из глобального списка, либо добавить новый)
[ID] ID регистрации <br/>
[VS_RACE_ID] код гонки <br/>
[NUM] порядковый номер регистрации <br/>
[VS_TRANSPONDER] код транспондера <br/>
[VS_USER_NAME] Имя гонщика <br/>
[IS_ACTIVE] участвует ли гонщик в следующем этапе <br/>
[VS_SOUND_EFFECT] включить звук для гонщика <br/>
[PILOT_TYPE] тип пилота (PRO, None-Pro, Freestyle) <br/>

### VS_STAGE - этап гонки
[ID] ID этапа<br/>
[RACE_ID] ID гонки<br/>
[STAGE_TYPE] тип этапа (практика/квалификация/гонка)<br/>
[FLAG_BY_PYLOT_TYPE] учитывать тип пилотов при создании групп<br/>
[STAGE_NUM] номер этапа<br/>
[CAPTION] название этапа<br/>
[COUNT_PILOTS_IN_GROUP] кол-во пилотов в группе<br/>
[CHANNELS] каналы<br/>
[LAPS] кол-во кругов<br/>
[MIN_LAP_TIME] минимальное время круга<br/>
[IS_GROUP_CREATED] флаг создания групп<br/>
[IS_SELECTED] флаг активности этапа<br/>

### VS_STAGE_GROUPS - Таблица разбиения пилотов по группам для каждого этапа
[GID] уникальный ключ<br/>
[STAGE_ID] клюя этапа<br/>
[GROUP_NUM] номер группы<br/>
[NUM_IN_GROUP] порядковый номер в группе<br/>
[PILOT] имя пилота (должно быть уникально, учитывается при регистрации)<br/>
[USER_REG_ID] ID на VS_REGISTRATION <br/>
[TRANSPONDER] код транспондера (может отличаться)<br/>
[CHANNEL] канал<br/>

Список всех таблиц базы данных в виде классов
https://github.com/kyo2010/VSTimeMachinGUI/tree/master/src/vs/time/kkv/models