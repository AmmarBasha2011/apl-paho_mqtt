# مكتبة paho_mqtt للغة APL

بروتوكول MQTT. كلمات عربية للغة APL تلف حزمة Python الحقيقية `paho`.

## التثبيت

```
عمار مكتبة تحميل paho_mqtt
```

أو من داخل مشروعك:

```apl
استورد paho
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `paho`، فلازم تكون متسطبة:

```
pip install paho-mqtt
```

## الكلمات اللي بتضيفها

**245 عنصراً عربياً** (الدوال: 119، الثوابت: 126).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ماكتي_مقت_استثناء_MQTT_استثناء` | `paho.mqtt.exception.MQTTException` | دالة |
| `ماكتي_مقت_استثناء_مالفورميد_باكيت` | `paho.mqtt.exception.MalformedPacket` | دالة |
| `ماكتي_مقت_باكيتيبيس_باكيت_أنواع` | `paho.mqtt.packettypes.PacketTypes` | دالة |
| `ماكتي_مقت_بروبيرتيس_اقرأ_UTF` | `paho.mqtt.properties.readUTF` | دالة |
| `ماكتي_مقت_بروبيرتيس_اقرأ_بايتات` | `paho.mqtt.properties.readBytes` | دالة |
| `ماكتي_مقت_بروبيرتيس_اقرأ_صحيح_16` | `paho.mqtt.properties.readInt16` | دالة |
| `ماكتي_مقت_بروبيرتيس_اقرأ_صحيح_32` | `paho.mqtt.properties.readInt32` | دالة |
| `ماكتي_مقت_بروبيرتيس_اكتب_UTF` | `paho.mqtt.properties.writeUTF` | دالة |
| `ماكتي_مقت_بروبيرتيس_اكتب_بايتات` | `paho.mqtt.properties.writeBytes` | دالة |
| `ماكتي_مقت_بروبيرتيس_اكتب_صحيح_16` | `paho.mqtt.properties.writeInt16` | دالة |
| `ماكتي_مقت_بروبيرتيس_اكتب_صحيح_32` | `paho.mqtt.properties.writeInt32` | دالة |
| `ماكتي_مقت_بروبيرتيس_بروبيرتيس` | `paho.mqtt.properties.Properties` | دالة |
| `ماكتي_مقت_بروبيرتيس_بروبيرتيس_اقرأ_بروبيرتي` | `paho.mqtt.properties.Properties.readProperty` | دالة |
| `ماكتي_مقت_بروبيرتيس_بروبيرتيس_اكتب_بروبيرتي` | `paho.mqtt.properties.Properties.writeProperty` | دالة |
| `ماكتي_مقت_بروبيرتيس_بروبيرتيس_الوس_مولتيبل` | `paho.mqtt.properties.Properties.allowsMultiple` | دالة |
| `ماكتي_مقت_بروبيرتيس_بروبيرتيس_امسح` | `paho.mqtt.properties.Properties.clear` | دالة |
| `ماكتي_مقت_بروبيرتيس_بروبيرتيس_باك` | `paho.mqtt.properties.Properties.pack` | دالة |
| `ماكتي_مقت_بروبيرتيس_بروبيرتيس_جسون` | `paho.mqtt.properties.Properties.json` | دالة |
| `ماكتي_مقت_بروبيرتيس_بروبيرتيس_جلب_اسم_فروم_يدينت` | `paho.mqtt.properties.Properties.getNameFromIdent` | دالة |
| `ماكتي_مقت_بروبيرتيس_بروبيرتيس_جلب_يدينت_فروم_اسم` | `paho.mqtt.properties.Properties.getIdentFromName` | دالة |
| `ماكتي_مقت_بروبيرتيس_بروبيرتيس_هل_يمبتي` | `paho.mqtt.properties.Properties.isEmpty` | دالة |
| `ماكتي_مقت_بروبيرتيس_بروبيرتيس_ونباك` | `paho.mqtt.properties.Properties.unpack` | دالة |
| `ماكتي_مقت_بروبيرتيس_فاريابل_بيت_ينتيجيرس` | `paho.mqtt.properties.VariableByteIntegers` | دالة |
| `ماكتي_مقت_بروبيرتيس_فاريابل_بيت_ينتيجيرس_ديكود` | `paho.mqtt.properties.VariableByteIntegers.decode` | دالة |
| `ماكتي_مقت_بروبيرتيس_فاريابل_بيت_ينتيجيرس_ينكود` | `paho.mqtt.properties.VariableByteIntegers.encode` | دالة |
| `ماكتي_مقت_بوبليش_سينجل` | `paho.mqtt.publish.single` | دالة |
| `ماكتي_مقت_بوبليش_مولتيبل` | `paho.mqtt.publish.multiple` | دالة |
| `ماكتي_مقت_ريسونكوديس_ريسون_كود` | `paho.mqtt.reasoncodes.ReasonCode` | دالة |
| `ماكتي_مقت_ريسونكوديس_ريسون_كود_باك` | `paho.mqtt.reasoncodes.ReasonCode.pack` | دالة |
| `ماكتي_مقت_ريسونكوديس_ريسون_كود_جسون` | `paho.mqtt.reasoncodes.ReasonCode.json` | دالة |
| `ماكتي_مقت_ريسونكوديس_ريسون_كود_جلب_اسم` | `paho.mqtt.reasoncodes.ReasonCode.getName` | دالة |
| `ماكتي_مقت_ريسونكوديس_ريسون_كود_جلب_يد` | `paho.mqtt.reasoncodes.ReasonCode.getId` | دالة |
| `ماكتي_مقت_ريسونكوديس_ريسون_كود_ضبط` | `paho.mqtt.reasoncodes.ReasonCode.set` | دالة |
| `ماكتي_مقت_ريسونكوديس_ريسون_كود_ونباك` | `paho.mqtt.reasoncodes.ReasonCode.unpack` | دالة |
| `ماكتي_مقت_ريسونكوديس_ريسون_كوديس` | `paho.mqtt.reasoncodes.ReasonCodes` | دالة |
| `ماكتي_مقت_سوبسكريب_رد_نداء` | `paho.mqtt.subscribe.callback` | دالة |
| `ماكتي_مقت_سوبسكريب_سيمبل` | `paho.mqtt.subscribe.simple` | دالة |
| `ماكتي_مقت_سوبسكريبيوبتيونس_MQTT_استثناء` | `paho.mqtt.subscribeoptions.MQTTException` | دالة |
| `ماكتي_مقت_سوبسكريبيوبتيونس_سوبسكريب_خيارات` | `paho.mqtt.subscribeoptions.SubscribeOptions` | دالة |
| `ماكتي_مقت_سوبسكريبيوبتيونس_سوبسكريب_خيارات_باك` | `paho.mqtt.subscribeoptions.SubscribeOptions.pack` | دالة |
| `ماكتي_مقت_سوبسكريبيوبتيونس_سوبسكريب_خيارات_جسون` | `paho.mqtt.subscribeoptions.SubscribeOptions.json` | دالة |
| `ماكتي_مقت_سوبسكريبيوبتيونس_سوبسكريب_خيارات_ونباك` | `paho.mqtt.subscribeoptions.SubscribeOptions.unpack` | دالة |
| `ماكتي_مقت_كلينت_MQTT_ميساج` | `paho.mqtt.client.MQTTMessage` | دالة |
| `ماكتي_مقت_كلينت_MQTT_ميساج_معلومات` | `paho.mqtt.client.MQTTMessageInfo` | دالة |
| `ماكتي_مقت_كلينت_MQTT_ميساج_معلومات_التالي` | `paho.mqtt.client.MQTTMessageInfo.next` | دالة |
| `ماكتي_مقت_كلينت_MQTT_ميساج_معلومات_انتظار_فور_بوبليش` | `paho.mqtt.client.MQTTMessageInfo.wait_for_publish` | دالة |
| `ماكتي_مقت_كلينت_MQTT_ميساج_معلومات_هل_بوبليشيد` | `paho.mqtt.client.MQTTMessageInfo.is_published` | دالة |
| `ماكتي_مقت_كلينت_توبيك_مطابقات_سوب` | `paho.mqtt.client.topic_matches_sub` | دالة |
| `ماكتي_مقت_كلينت_خطأ_نص` | `paho.mqtt.client.error_string` | دالة |
| `ماكتي_مقت_كلينت_ديسكونيكت_أعلام` | `paho.mqtt.client.DisconnectFlags` | دالة |
| `ماكتي_مقت_كلينت_كلينت` | `paho.mqtt.client.Client` | دالة |
| `ماكتي_مقت_كلينت_كلينت_أسقط_اوت_ميساجيس` | `paho.mqtt.client.Client.drop_out_messages` | دالة |
| `ماكتي_مقت_كلينت_كلينت_أقصى_كويويد_ميساجيس_ضبط` | `paho.mqtt.client.Client.max_queued_messages_set` | دالة |
| `ماكتي_مقت_كلينت_كلينت_أقصى_ينفليغت_ميساجيس_ضبط` | `paho.mqtt.client.Client.max_inflight_messages_set` | دالة |
| `ماكتي_مقت_كلينت_كلينت_اك` | `paho.mqtt.client.Client.ack` | دالة |
| `ماكتي_مقت_كلينت_كلينت_بر_كونيكت_رد_نداء` | `paho.mqtt.client.Client.pre_connect_callback` | دالة |
| `ماكتي_مقت_كلينت_كلينت_بروكسي_ضبط` | `paho.mqtt.client.Client.proxy_set` | دالة |
| `ماكتي_مقت_كلينت_كلينت_بوبليش` | `paho.mqtt.client.Client.publish` | دالة |
| `ماكتي_مقت_كلينت_كلينت_بوبليش_رد_نداء` | `paho.mqtt.client.Client.publish_callback` | دالة |
| `ماكتي_مقت_كلينت_كلينت_تلس_ضبط` | `paho.mqtt.client.Client.tls_set` | دالة |
| `ماكتي_مقت_كلينت_كلينت_تلس_ضبط_كونتيكست` | `paho.mqtt.client.Client.tls_set_context` | دالة |
| `ماكتي_مقت_كلينت_كلينت_تلس_ينسيكور_ضبط` | `paho.mqtt.client.Client.tls_insecure_set` | دالة |
| `ماكتي_مقت_كلينت_كلينت_توبيك_رد_نداء` | `paho.mqtt.client.Client.topic_callback` | دالة |
| `ماكتي_مقت_كلينت_كلينت_ديسابل_لوجير` | `paho.mqtt.client.Client.disable_logger` | دالة |
| `ماكتي_مقت_كلينت_كلينت_ديسكونيكت` | `paho.mqtt.client.Client.disconnect` | دالة |
| `ماكتي_مقت_كلينت_كلينت_ديسكونيكت_رد_نداء` | `paho.mqtt.client.Client.disconnect_callback` | دالة |
| `ماكتي_مقت_كلينت_كلينت_ريكونيكت` | `paho.mqtt.client.Client.reconnect` | دالة |
| `ماكتي_مقت_كلينت_كلينت_ريكونيكت_تأخير_ضبط` | `paho.mqtt.client.Client.reconnect_delay_set` | دالة |
| `ماكتي_مقت_كلينت_كلينت_رينيتياليس` | `paho.mqtt.client.Client.reinitialise` | دالة |
| `ماكتي_مقت_كلينت_كلينت_سجل_رد_نداء` | `paho.mqtt.client.Client.log_callback` | دالة |
| `ماكتي_مقت_كلينت_كلينت_سوبسكريب` | `paho.mqtt.client.Client.subscribe` | دالة |
| `ماكتي_مقت_كلينت_كلينت_سوبسكريب_رد_نداء` | `paho.mqtt.client.Client.subscribe_callback` | دالة |
| `ماكتي_مقت_كلينت_كلينت_سوكيت` | `paho.mqtt.client.Client.socket` | دالة |
| `ماكتي_مقت_كلينت_كلينت_سوكيت_أغلق_رد_نداء` | `paho.mqtt.client.Client.socket_close_callback` | دالة |
| `ماكتي_مقت_كلينت_كلينت_سوكيت_افتح_رد_نداء` | `paho.mqtt.client.Client.socket_open_callback` | دالة |
| `ماكتي_مقت_كلينت_كلينت_سوكيت_ريجيستير_اكتب_رد_نداء` | `paho.mqtt.client.Client.socket_register_write_callback` | دالة |
| `ماكتي_مقت_كلينت_كلينت_سوكيت_ونريجيستير_اكتب_رد_نداء` | `paho.mqtt.client.Client.socket_unregister_write_callback` | دالة |
| `ماكتي_مقت_كلينت_كلينت_كونيكت` | `paho.mqtt.client.Client.connect` | دالة |
| `ماكتي_مقت_كلينت_كلينت_كونيكت_اسينك` | `paho.mqtt.client.Client.connect_async` | دالة |
| `ماكتي_مقت_كلينت_كلينت_كونيكت_رد_نداء` | `paho.mqtt.client.Client.connect_callback` | دالة |
| `ماكتي_مقت_كلينت_كلينت_كونيكت_سرف` | `paho.mqtt.client.Client.connect_srv` | دالة |
| `ماكتي_مقت_كلينت_كلينت_كونيكت_فيل_رد_نداء` | `paho.mqtt.client.Client.connect_fail_callback` | دالة |
| `ماكتي_مقت_كلينت_كلينت_لوب` | `paho.mqtt.client.Client.loop` | دالة |
| `ماكتي_مقت_كلينت_كلينت_لوب_إيقاف` | `paho.mqtt.client.Client.loop_stop` | دالة |
| `ماكتي_مقت_كلينت_كلينت_لوب_اقرأ` | `paho.mqtt.client.Client.loop_read` | دالة |
| `ماكتي_مقت_كلينت_كلينت_لوب_اكتب` | `paho.mqtt.client.Client.loop_write` | دالة |
| `ماكتي_مقت_كلينت_كلينت_لوب_بدء` | `paho.mqtt.client.Client.loop_start` | دالة |
| `ماكتي_مقت_كلينت_كلينت_لوب_فوريفير` | `paho.mqtt.client.Client.loop_forever` | دالة |
| `ماكتي_مقت_كلينت_كلينت_لوب_ميسك` | `paho.mqtt.client.Client.loop_misc` | دالة |
| `ماكتي_مقت_كلينت_كلينت_مانوال_اك_ضبط` | `paho.mqtt.client.Client.manual_ack_set` | دالة |
| `ماكتي_مقت_كلينت_كلينت_ميساج_رد_نداء` | `paho.mqtt.client.Client.message_callback` | دالة |
| `ماكتي_مقت_كلينت_كلينت_ميساج_رد_نداء_أضف` | `paho.mqtt.client.Client.message_callback_add` | دالة |
| `ماكتي_مقت_كلينت_كلينت_ميساج_رد_نداء_احذف` | `paho.mqtt.client.Client.message_callback_remove` | دالة |
| `ماكتي_مقت_كلينت_كلينت_هل_كونيكتيد` | `paho.mqtt.client.Client.is_connected` | دالة |
| `ماكتي_مقت_كلينت_كلينت_وانت_اكتب` | `paho.mqtt.client.Client.want_write` | دالة |
| `ماكتي_مقت_كلينت_كلينت_وس_ضبط_خيارات` | `paho.mqtt.client.Client.ws_set_options` | دالة |
| `ماكتي_مقت_كلينت_كلينت_وسير_بيانات_جلب` | `paho.mqtt.client.Client.user_data_get` | دالة |
| `ماكتي_مقت_كلينت_كلينت_وسير_بيانات_ضبط` | `paho.mqtt.client.Client.user_data_set` | دالة |
| `ماكتي_مقت_كلينت_كلينت_وسيرنام_بو_ضبط` | `paho.mqtt.client.Client.username_pw_set` | دالة |
| `ماكتي_مقت_كلينت_كلينت_ونسوبسكريب` | `paho.mqtt.client.Client.unsubscribe` | دالة |
| `ماكتي_مقت_كلينت_كلينت_ونسوبسكريب_رد_نداء` | `paho.mqtt.client.Client.unsubscribe_callback` | دالة |
| `ماكتي_مقت_كلينت_كلينت_ويل_امسح` | `paho.mqtt.client.Client.will_clear` | دالة |
| `ماكتي_مقت_كلينت_كلينت_ويل_ضبط` | `paho.mqtt.client.Client.will_set` | دالة |
| `ماكتي_مقت_كلينت_كلينت_ينابل_بريدج_نمط` | `paho.mqtt.client.Client.enable_bridge_mode` | دالة |
| `ماكتي_مقت_كلينت_كلينت_ينابل_لوجير` | `paho.mqtt.client.Client.enable_logger` | دالة |
| `ماكتي_مقت_كلينت_كوناك_نص` | `paho.mqtt.client.connack_string` | دالة |
| `ماكتي_مقت_كلينت_كونفيرت_ديسكونيكت_خطأ_كود_إلى_ريسون_كود` | `paho.mqtt.client.convert_disconnect_error_code_to_reason_code` | دالة |
| `ماكتي_مقت_كلينت_كونيكت_أعلام` | `paho.mqtt.client.ConnectFlags` | دالة |
| `ماكتي_مقت_كلينت_ويبسوكيت_كونيكتيون_خطأ` | `paho.mqtt.client.WebsocketConnectionError` | دالة |
| `ماكتي_مقت_ماتشير_MQTT_ماتشير` | `paho.mqtt.matcher.MQTTMatcher` | دالة |
| `ماكتي_مقت_ماتشير_MQTT_ماتشير_تكرار_طابق` | `paho.mqtt.matcher.MQTTMatcher.iter_match` | دالة |
| `ماكتي_مقت_ينومس_MQTT_بروتوكول_فيرسيون` | `paho.mqtt.enums.MQTTProtocolVersion` | دالة |
| `ماكتي_مقت_ينومس_MQTT_خطأ_كود` | `paho.mqtt.enums.MQTTErrorCode` | دالة |
| `ماكتي_مقت_ينومس_باهو_كلينت_نمط` | `paho.mqtt.enums.PahoClientMode` | دالة |
| `ماكتي_مقت_ينومس_رد_نداء_API_فيرسيون` | `paho.mqtt.enums.CallbackAPIVersion` | دالة |
| `ماكتي_مقت_ينومس_سجل_ليفيل` | `paho.mqtt.enums.LogLevel` | دالة |
| `ماكتي_مقت_ينومس_كوناك_كود` | `paho.mqtt.enums.ConnackCode` | دالة |
| `ماكتي_مقت_ينومس_ميساج_حالة` | `paho.mqtt.enums.MessageState` | دالة |
| `ماكتي_مقت_ينومس_ميساج_نوع` | `paho.mqtt.enums.MessageType` | دالة |
| `ماكتي_مقت_باكيتيبيس_باكيت_أنواع_AUTH` | `paho.mqtt.packettypes.PacketTypes.AUTH` | ثابت |
| `ماكتي_مقت_باكيتيبيس_باكيت_أنواع_بوباك` | `paho.mqtt.packettypes.PacketTypes.PUBACK` | ثابت |
| `ماكتي_مقت_باكيتيبيس_باكيت_أنواع_بوبريك` | `paho.mqtt.packettypes.PacketTypes.PUBREC` | ثابت |
| `ماكتي_مقت_باكيتيبيس_باكيت_أنواع_بوبريل` | `paho.mqtt.packettypes.PacketTypes.PUBREL` | ثابت |
| `ماكتي_مقت_باكيتيبيس_باكيت_أنواع_بوبكومب` | `paho.mqtt.packettypes.PacketTypes.PUBCOMP` | ثابت |
| `ماكتي_مقت_باكيتيبيس_باكيت_أنواع_بوبليش` | `paho.mqtt.packettypes.PacketTypes.PUBLISH` | ثابت |
| `ماكتي_مقت_باكيتيبيس_باكيت_أنواع_بينجريسب` | `paho.mqtt.packettypes.PacketTypes.PINGRESP` | ثابت |
| `ماكتي_مقت_باكيتيبيس_باكيت_أنواع_بينجريق` | `paho.mqtt.packettypes.PacketTypes.PINGREQ` | ثابت |
| `ماكتي_مقت_باكيتيبيس_باكيت_أنواع_ديسكونيكت` | `paho.mqtt.packettypes.PacketTypes.DISCONNECT` | ثابت |
| `ماكتي_مقت_باكيتيبيس_باكيت_أنواع_سوباك` | `paho.mqtt.packettypes.PacketTypes.SUBACK` | ثابت |
| `ماكتي_مقت_باكيتيبيس_باكيت_أنواع_سوبسكريب` | `paho.mqtt.packettypes.PacketTypes.SUBSCRIBE` | ثابت |
| `ماكتي_مقت_باكيتيبيس_باكيت_أنواع_كوناك` | `paho.mqtt.packettypes.PacketTypes.CONNACK` | ثابت |
| `ماكتي_مقت_باكيتيبيس_باكيت_أنواع_كونيكت` | `paho.mqtt.packettypes.PacketTypes.CONNECT` | ثابت |
| `ماكتي_مقت_باكيتيبيس_باكيت_أنواع_ونسوباك` | `paho.mqtt.packettypes.PacketTypes.UNSUBACK` | ثابت |
| `ماكتي_مقت_باكيتيبيس_باكيت_أنواع_ونسوبسكريب` | `paho.mqtt.packettypes.PacketTypes.UNSUBSCRIBE` | ثابت |
| `ماكتي_مقت_باكيتيبيس_باكيت_أنواع_ويلميساج` | `paho.mqtt.packettypes.PacketTypes.WILLMESSAGE` | ثابت |
| `ماكتي_مقت_بوبليش_TYPE_تشيكينج` | `paho.mqtt.publish.TYPE_CHECKING` | ثابت |
| `ماكتي_مقت_سوبسكريبيوبتيونس_سوبسكريب_خيارات_ريتين_DO_NOT_SEND` | `paho.mqtt.subscribeoptions.SubscribeOptions.RETAIN_DO_NOT_SEND` | ثابت |
| `ماكتي_مقت_سوبسكريبيوبتيونس_سوبسكريب_خيارات_ريتين_SEND_IF_NEW_SUB` | `paho.mqtt.subscribeoptions.SubscribeOptions.RETAIN_SEND_IF_NEW_SUB` | ثابت |
| `ماكتي_مقت_سوبسكريبيوبتيونس_سوبسكريب_خيارات_ريتين_SEND_ON_سوبسكريب` | `paho.mqtt.subscribeoptions.SubscribeOptions.RETAIN_SEND_ON_SUBSCRIBE` | ثابت |
| `ماكتي_مقت_كلينت_AUTH` | `paho.mqtt.client.AUTH` | ثابت |
| `ماكتي_مقت_كلينت_HAVE_DNS` | `paho.mqtt.client.HAVE_DNS` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_CLEAN_START_FIRST_ONLY` | `paho.mqtt.client.MQTT_CLEAN_START_FIRST_ONLY` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_ERR_ACL_دينيد` | `paho.mqtt.client.MQTT_ERR_ACL_DENIED` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_ERR_AGAIN` | `paho.mqtt.client.MQTT_ERR_AGAIN` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_ERR_AUTH` | `paho.mqtt.client.MQTT_ERR_AUTH` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_ERR_CONN_LOST` | `paho.mqtt.client.MQTT_ERR_CONN_LOST` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_ERR_CONN_ريفوسيد` | `paho.mqtt.client.MQTT_ERR_CONN_REFUSED` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_ERR_ERRNO` | `paho.mqtt.client.MQTT_ERR_ERRNO` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_ERR_INVAL` | `paho.mqtt.client.MQTT_ERR_INVAL` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_ERR_NOMEM` | `paho.mqtt.client.MQTT_ERR_NOMEM` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_ERR_NOT_FOUND` | `paho.mqtt.client.MQTT_ERR_NOT_FOUND` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_ERR_NOT_سوبورتيد` | `paho.mqtt.client.MQTT_ERR_NOT_SUPPORTED` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_ERR_NO_CONN` | `paho.mqtt.client.MQTT_ERR_NO_CONN` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_ERR_QUEUE_SIZE` | `paho.mqtt.client.MQTT_ERR_QUEUE_SIZE` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_ERR_TLS` | `paho.mqtt.client.MQTT_ERR_TLS` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_ERR_بروتوكول` | `paho.mqtt.client.MQTT_ERR_PROTOCOL` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_ERR_بيلود_SIZE` | `paho.mqtt.client.MQTT_ERR_PAYLOAD_SIZE` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_ERR_سوكسيس` | `paho.mqtt.client.MQTT_ERR_SUCCESS` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_ERR_كيباليف` | `paho.mqtt.client.MQTT_ERR_KEEPALIVE` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_ERR_ونكنون` | `paho.mqtt.client.MQTT_ERR_UNKNOWN` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_LOG_DEBUG` | `paho.mqtt.client.MQTT_LOG_DEBUG` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_LOG_ERR` | `paho.mqtt.client.MQTT_LOG_ERR` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_LOG_INFO` | `paho.mqtt.client.MQTT_LOG_INFO` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_LOG_نوتيك` | `paho.mqtt.client.MQTT_LOG_NOTICE` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_LOG_وارنينج` | `paho.mqtt.client.MQTT_LOG_WARNING` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_بريدج` | `paho.mqtt.client.MQTT_BRIDGE` | ثابت |
| `ماكتي_مقت_كلينت_MQTT_كلينت` | `paho.mqtt.client.MQTT_CLIENT` | ثابت |
| `ماكتي_مقت_كلينت_TYPE_تشيكينج` | `paho.mqtt.client.TYPE_CHECKING` | ثابت |
| `ماكتي_مقت_كلينت_بوباك` | `paho.mqtt.client.PUBACK` | ثابت |
| `ماكتي_مقت_كلينت_بوبريك` | `paho.mqtt.client.PUBREC` | ثابت |
| `ماكتي_مقت_كلينت_بوبريل` | `paho.mqtt.client.PUBREL` | ثابت |
| `ماكتي_مقت_كلينت_بوبكومب` | `paho.mqtt.client.PUBCOMP` | ثابت |
| `ماكتي_مقت_كلينت_بوبليش` | `paho.mqtt.client.PUBLISH` | ثابت |
| `ماكتي_مقت_كلينت_بينجريسب` | `paho.mqtt.client.PINGRESP` | ثابت |
| `ماكتي_مقت_كلينت_بينجريق` | `paho.mqtt.client.PINGREQ` | ثابت |
| `ماكتي_مقت_كلينت_ديسكونيكت` | `paho.mqtt.client.DISCONNECT` | ثابت |
| `ماكتي_مقت_كلينت_سوباك` | `paho.mqtt.client.SUBACK` | ثابت |
| `ماكتي_مقت_كلينت_سوبسكريب` | `paho.mqtt.client.SUBSCRIBE` | ثابت |
| `ماكتي_مقت_كلينت_كوناك` | `paho.mqtt.client.CONNACK` | ثابت |
| `ماكتي_مقت_كلينت_كوناك_اكسيبتيد` | `paho.mqtt.client.CONNACK_ACCEPTED` | ثابت |
| `ماكتي_مقت_كلينت_كوناك_ريفوسيد_BAD_وسيرنام_باسورد` | `paho.mqtt.client.CONNACK_REFUSED_BAD_USERNAME_PASSWORD` | ثابت |
| `ماكتي_مقت_كلينت_كوناك_ريفوسيد_NOT_اوثوريزيد` | `paho.mqtt.client.CONNACK_REFUSED_NOT_AUTHORIZED` | ثابت |
| `ماكتي_مقت_كلينت_كوناك_ريفوسيد_بروتوكول_فيرسيون` | `paho.mqtt.client.CONNACK_REFUSED_PROTOCOL_VERSION` | ثابت |
| `ماكتي_مقت_كلينت_كوناك_ريفوسيد_سيرفير_ونافيلابل` | `paho.mqtt.client.CONNACK_REFUSED_SERVER_UNAVAILABLE` | ثابت |
| `ماكتي_مقت_كلينت_كوناك_ريفوسيد_يدينتيفير_ريجيكتيد` | `paho.mqtt.client.CONNACK_REFUSED_IDENTIFIER_REJECTED` | ثابت |
| `ماكتي_مقت_كلينت_كونيكت` | `paho.mqtt.client.CONNECT` | ثابت |
| `ماكتي_مقت_كلينت_ونسوباك` | `paho.mqtt.client.UNSUBACK` | ثابت |
| `ماكتي_مقت_كلينت_ونسوبسكريب` | `paho.mqtt.client.UNSUBSCRIBE` | ثابت |
| `ماكتي_مقت_كلينت_يجين` | `paho.mqtt.client.EAGAIN` | ثابت |
| `ماكتي_مقت_ينومس_MQTT_خطأ_كود_MQTT_ERR_ACL_دينيد` | `paho.mqtt.enums.MQTTErrorCode.MQTT_ERR_ACL_DENIED` | ثابت |
| `ماكتي_مقت_ينومس_MQTT_خطأ_كود_MQTT_ERR_AGAIN` | `paho.mqtt.enums.MQTTErrorCode.MQTT_ERR_AGAIN` | ثابت |
| `ماكتي_مقت_ينومس_MQTT_خطأ_كود_MQTT_ERR_AUTH` | `paho.mqtt.enums.MQTTErrorCode.MQTT_ERR_AUTH` | ثابت |
| `ماكتي_مقت_ينومس_MQTT_خطأ_كود_MQTT_ERR_CONN_LOST` | `paho.mqtt.enums.MQTTErrorCode.MQTT_ERR_CONN_LOST` | ثابت |
| `ماكتي_مقت_ينومس_MQTT_خطأ_كود_MQTT_ERR_CONN_ريفوسيد` | `paho.mqtt.enums.MQTTErrorCode.MQTT_ERR_CONN_REFUSED` | ثابت |
| `ماكتي_مقت_ينومس_MQTT_خطأ_كود_MQTT_ERR_ERRNO` | `paho.mqtt.enums.MQTTErrorCode.MQTT_ERR_ERRNO` | ثابت |
| `ماكتي_مقت_ينومس_MQTT_خطأ_كود_MQTT_ERR_INVAL` | `paho.mqtt.enums.MQTTErrorCode.MQTT_ERR_INVAL` | ثابت |
| `ماكتي_مقت_ينومس_MQTT_خطأ_كود_MQTT_ERR_NOMEM` | `paho.mqtt.enums.MQTTErrorCode.MQTT_ERR_NOMEM` | ثابت |
| `ماكتي_مقت_ينومس_MQTT_خطأ_كود_MQTT_ERR_NOT_FOUND` | `paho.mqtt.enums.MQTTErrorCode.MQTT_ERR_NOT_FOUND` | ثابت |
| `ماكتي_مقت_ينومس_MQTT_خطأ_كود_MQTT_ERR_NOT_سوبورتيد` | `paho.mqtt.enums.MQTTErrorCode.MQTT_ERR_NOT_SUPPORTED` | ثابت |
| `ماكتي_مقت_ينومس_MQTT_خطأ_كود_MQTT_ERR_NO_CONN` | `paho.mqtt.enums.MQTTErrorCode.MQTT_ERR_NO_CONN` | ثابت |
| `ماكتي_مقت_ينومس_MQTT_خطأ_كود_MQTT_ERR_QUEUE_SIZE` | `paho.mqtt.enums.MQTTErrorCode.MQTT_ERR_QUEUE_SIZE` | ثابت |
| `ماكتي_مقت_ينومس_MQTT_خطأ_كود_MQTT_ERR_TLS` | `paho.mqtt.enums.MQTTErrorCode.MQTT_ERR_TLS` | ثابت |
| `ماكتي_مقت_ينومس_MQTT_خطأ_كود_MQTT_ERR_بروتوكول` | `paho.mqtt.enums.MQTTErrorCode.MQTT_ERR_PROTOCOL` | ثابت |
| `ماكتي_مقت_ينومس_MQTT_خطأ_كود_MQTT_ERR_بيلود_SIZE` | `paho.mqtt.enums.MQTTErrorCode.MQTT_ERR_PAYLOAD_SIZE` | ثابت |
| `ماكتي_مقت_ينومس_MQTT_خطأ_كود_MQTT_ERR_سوكسيس` | `paho.mqtt.enums.MQTTErrorCode.MQTT_ERR_SUCCESS` | ثابت |
| `ماكتي_مقت_ينومس_MQTT_خطأ_كود_MQTT_ERR_كيباليف` | `paho.mqtt.enums.MQTTErrorCode.MQTT_ERR_KEEPALIVE` | ثابت |
| `ماكتي_مقت_ينومس_MQTT_خطأ_كود_MQTT_ERR_ونكنون` | `paho.mqtt.enums.MQTTErrorCode.MQTT_ERR_UNKNOWN` | ثابت |
| `ماكتي_مقت_ينومس_باهو_كلينت_نمط_MQTT_بريدج` | `paho.mqtt.enums.PahoClientMode.MQTT_BRIDGE` | ثابت |
| `ماكتي_مقت_ينومس_باهو_كلينت_نمط_MQTT_كلينت` | `paho.mqtt.enums.PahoClientMode.MQTT_CLIENT` | ثابت |
| `ماكتي_مقت_ينومس_سجل_ليفيل_MQTT_LOG_DEBUG` | `paho.mqtt.enums.LogLevel.MQTT_LOG_DEBUG` | ثابت |
| `ماكتي_مقت_ينومس_سجل_ليفيل_MQTT_LOG_ERR` | `paho.mqtt.enums.LogLevel.MQTT_LOG_ERR` | ثابت |
| `ماكتي_مقت_ينومس_سجل_ليفيل_MQTT_LOG_INFO` | `paho.mqtt.enums.LogLevel.MQTT_LOG_INFO` | ثابت |
| `ماكتي_مقت_ينومس_سجل_ليفيل_MQTT_LOG_نوتيك` | `paho.mqtt.enums.LogLevel.MQTT_LOG_NOTICE` | ثابت |
| `ماكتي_مقت_ينومس_سجل_ليفيل_MQTT_LOG_وارنينج` | `paho.mqtt.enums.LogLevel.MQTT_LOG_WARNING` | ثابت |
| `ماكتي_مقت_ينومس_كوناك_كود_كوناك_اكسيبتيد` | `paho.mqtt.enums.ConnackCode.CONNACK_ACCEPTED` | ثابت |
| `ماكتي_مقت_ينومس_كوناك_كود_كوناك_ريفوسيد_BAD_وسيرنام_باسورد` | `paho.mqtt.enums.ConnackCode.CONNACK_REFUSED_BAD_USERNAME_PASSWORD` | ثابت |
| `ماكتي_مقت_ينومس_كوناك_كود_كوناك_ريفوسيد_NOT_اوثوريزيد` | `paho.mqtt.enums.ConnackCode.CONNACK_REFUSED_NOT_AUTHORIZED` | ثابت |
| `ماكتي_مقت_ينومس_كوناك_كود_كوناك_ريفوسيد_بروتوكول_فيرسيون` | `paho.mqtt.enums.ConnackCode.CONNACK_REFUSED_PROTOCOL_VERSION` | ثابت |
| `ماكتي_مقت_ينومس_كوناك_كود_كوناك_ريفوسيد_سيرفير_ونافيلابل` | `paho.mqtt.enums.ConnackCode.CONNACK_REFUSED_SERVER_UNAVAILABLE` | ثابت |
| `ماكتي_مقت_ينومس_كوناك_كود_كوناك_ريفوسيد_يدينتيفير_ريجيكتيد` | `paho.mqtt.enums.ConnackCode.CONNACK_REFUSED_IDENTIFIER_REJECTED` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_حالة_MQTT_MS_SEND_بوبريك` | `paho.mqtt.enums.MessageState.MQTT_MS_SEND_PUBREC` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_حالة_MQTT_MS_WAIT_FOR_بوباك` | `paho.mqtt.enums.MessageState.MQTT_MS_WAIT_FOR_PUBACK` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_حالة_MQTT_MS_WAIT_FOR_بوبريك` | `paho.mqtt.enums.MessageState.MQTT_MS_WAIT_FOR_PUBREC` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_حالة_MQTT_MS_WAIT_FOR_بوبريل` | `paho.mqtt.enums.MessageState.MQTT_MS_WAIT_FOR_PUBREL` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_حالة_MQTT_MS_WAIT_FOR_بوبكومب` | `paho.mqtt.enums.MessageState.MQTT_MS_WAIT_FOR_PUBCOMP` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_حالة_MQTT_MS_بوبليش` | `paho.mqtt.enums.MessageState.MQTT_MS_PUBLISH` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_حالة_MQTT_MS_ريسيند_بوبريل` | `paho.mqtt.enums.MessageState.MQTT_MS_RESEND_PUBREL` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_حالة_MQTT_MS_ريسيند_بوبكومب` | `paho.mqtt.enums.MessageState.MQTT_MS_RESEND_PUBCOMP` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_حالة_MQTT_MS_كويويد` | `paho.mqtt.enums.MessageState.MQTT_MS_QUEUED` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_حالة_MQTT_MS_ينفاليد` | `paho.mqtt.enums.MessageState.MQTT_MS_INVALID` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_نوع_AUTH` | `paho.mqtt.enums.MessageType.AUTH` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_نوع_بوباك` | `paho.mqtt.enums.MessageType.PUBACK` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_نوع_بوبريك` | `paho.mqtt.enums.MessageType.PUBREC` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_نوع_بوبريل` | `paho.mqtt.enums.MessageType.PUBREL` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_نوع_بوبكومب` | `paho.mqtt.enums.MessageType.PUBCOMP` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_نوع_بوبليش` | `paho.mqtt.enums.MessageType.PUBLISH` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_نوع_بينجريسب` | `paho.mqtt.enums.MessageType.PINGRESP` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_نوع_بينجريق` | `paho.mqtt.enums.MessageType.PINGREQ` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_نوع_ديسكونيكت` | `paho.mqtt.enums.MessageType.DISCONNECT` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_نوع_سوباك` | `paho.mqtt.enums.MessageType.SUBACK` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_نوع_سوبسكريب` | `paho.mqtt.enums.MessageType.SUBSCRIBE` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_نوع_كوناك` | `paho.mqtt.enums.MessageType.CONNACK` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_نوع_كونيكت` | `paho.mqtt.enums.MessageType.CONNECT` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_نوع_ونسوباك` | `paho.mqtt.enums.MessageType.UNSUBACK` | ثابت |
| `ماكتي_مقت_ينومس_ميساج_نوع_ونسوبسكريب` | `paho.mqtt.enums.MessageType.UNSUBSCRIBE` | ثابت |
