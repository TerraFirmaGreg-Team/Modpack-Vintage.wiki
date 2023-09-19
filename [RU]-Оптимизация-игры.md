**Минимальное кол-во ОЗУ**: _4гб_, но в таком случае игра скорее всего время от времени будет фризить.

**Оптимальное кол-во ОЗУ**: _6гб_, с таким кол-вом ОЗУ играю я сам и не испытываю никаких проблем.

**Идеальное кол-во ОЗУ**: _8-10гб_, больше выделять не нужно, так как Java криво работает с большим кол-вом ОЗУ.

**Моды которые вы можете удалить без вреда модпаку**:
1. AmbientSounds
2. BetterFoliage
3. Blur
4. ChunkAnimator
5. DynamicSurroundings
6. ItemPhysic Lite
7. SoundFilters
8. Если вы не играете на нашем сервере, то так же можете удалить все моды с припиской **oxygen**.

**Параметры запуска игры (прописываются в настройках вашего лаунчера)**: 

`-Xmx8G -Xms4G -XX: +DisableExplicitGC -XX:+UseConcMarkSweepGC -XX:+UseParNewGC -XX:+UseNUMA -XX:+CMSParallelRemarkEnabled -XX:MaxTenuringThreshold=15 -XX:MaxGCPauseMillis=30 -XX:GCPauseIntervalMillis=150 -XX:+UseAdaptiveGCBoundary -XX:-UseGCOverheadLimit -XX:+UseBiasedLocking -XX:SurvivorRatio=8 -XX:TargetSurvivorRatio=90 -XX:MaxTenuringThreshold=15 -Dfml.ignorePatchDiscrepancies=true -Dfml.ignoreInvalidMinecraftCertificates=true -XX:+UseFastAccessorMethods -XX:+UseCompressedOops -XX:+OptimizeStringConcat -XX:+AggressiveOpts -XX:ReservedCodeCacheSize=2048m -XX:+UseCodeCacheFlushing -XX:SoftRefLRUPolicyMSPerMB=10000 -XX:ParallelGCThreads=2`

**Включите этот [ресурспак](https://github.com/TerraFirmaGreg-New-Horizons/TFG-NewHorizons-1.12.2/blob/main/normal/overrides/resourcepacks/TFC%2BFlorae%2BLite.zip), чтобы включить «облегченный» режим. Тогда сборка будет потреблять значительно меньше оперативной памяти. С версии 4.1.1 он есть в модпаке, нужно его включить**