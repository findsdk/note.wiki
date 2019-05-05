1、设置自动收集为false
manifest文件
    
            <meta-data
            android:name="firebase_crashlytics_collection_enabled"
            android:value="false" />

2、初始化设置

    val fabric = Fabric.Builder(this)
                    .kits(Crashlytics())
                    .debuggable(false)           // Enables Crashlytics debugger
                    .build()
            Fabric.with(fabric)