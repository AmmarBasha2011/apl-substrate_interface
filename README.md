Last updated: 2026-12-05

# مكتبة substrate_interface للغة APL

مكتبة substrateinterface للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `substrateinterface`.

## التثبيت

```
عمار مكتبة تحميل substrate_interface
```

أو من داخل مشروعك:

```apl
استورد substrateinterface
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `substrateinterface`، فلازم تكون متسطبة:

```
pip install substrate-interface
```

## الكلمات اللي بتضيفها

**239 عنصراً عربياً** (الدوال: 202، الثوابت: 37).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك` | `substrateinterface.base.SubstrateInterface` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_أغلق` | `substrateinterface.base.SubstrateInterface.close` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_إنشاء_ستوراج_مفتاح` | `substrateinterface.base.SubstrateInterface.create_storage_key` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_إنشاء_سكال_وبجيكت` | `substrateinterface.base.SubstrateInterface.create_scale_object` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_إنشاء_سيجنيد_يكسترينسيك` | `substrateinterface.base.SubstrateInterface.create_signed_extrinsic` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_إنشاء_مولتيسيج_يكسترينسيك` | `substrateinterface.base.SubstrateInterface.create_multisig_extrinsic` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_إنشاء_ونسيجنيد_يكسترينسيك` | `substrateinterface.base.SubstrateInterface.create_unsigned_extrinsic` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_ابلي_نوع_ريجيستري_بريسيتس` | `substrateinterface.base.SubstrateInterface.apply_type_registry_presets` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_اكاونت_نونك` | `substrateinterface.base.SubstrateInterface.get_account_nonce` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_بلوك` | `substrateinterface.base.SubstrateInterface.get_block` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_بلوك_تيميستامب` | `substrateinterface.base.SubstrateInterface.get_block_timestamp` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_بلوك_رقم` | `substrateinterface.base.SubstrateInterface.get_block_number` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_بلوك_رونتيم_فيرسيون` | `substrateinterface.base.SubstrateInterface.get_block_runtime_version` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_بلوك_ميتاداتا` | `substrateinterface.base.SubstrateInterface.get_block_metadata` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_بلوك_هاش` | `substrateinterface.base.SubstrateInterface.get_block_hash` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_بلوك_هيدير` | `substrateinterface.base.SubstrateInterface.get_block_header` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_بيمينت_معلومات` | `substrateinterface.base.SubstrateInterface.get_payment_info` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_رونتيم_ميتاداتا` | `substrateinterface.base.SubstrateInterface.get_runtime_metadata` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_ستوراج_حسب_مفتاح` | `substrateinterface.base.SubstrateInterface.get_storage_by_key` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_سلسلة_رأس` | `substrateinterface.base.SubstrateInterface.get_chain_head` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_سلسلة_فيناليسيد_رأس` | `substrateinterface.base.SubstrateInterface.get_chain_finalised_head` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_كونستانت` | `substrateinterface.base.SubstrateInterface.get_constant` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_ميتاداتا` | `substrateinterface.base.SubstrateInterface.get_metadata` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_ميتاداتا_استدعاء_فونكتيون` | `substrateinterface.base.SubstrateInterface.get_metadata_call_function` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_ميتاداتا_استدعاء_فونكتيونس` | `substrateinterface.base.SubstrateInterface.get_metadata_call_functions` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_ميتاداتا_خطأ` | `substrateinterface.base.SubstrateInterface.get_metadata_error` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_ميتاداتا_رونتيم_استدعاء_فونكتيون` | `substrateinterface.base.SubstrateInterface.get_metadata_runtime_call_function` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_ميتاداتا_رونتيم_استدعاء_فونكتيونس` | `substrateinterface.base.SubstrateInterface.get_metadata_runtime_call_functions` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_ميتاداتا_ستوراج_فونكتيون` | `substrateinterface.base.SubstrateInterface.get_metadata_storage_function` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_ميتاداتا_ستوراج_فونكتيونس` | `substrateinterface.base.SubstrateInterface.get_metadata_storage_functions` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_ميتاداتا_كونستانت` | `substrateinterface.base.SubstrateInterface.get_metadata_constant` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_ميتاداتا_كونستانتس` | `substrateinterface.base.SubstrateInterface.get_metadata_constants` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_ميتاداتا_مودول` | `substrateinterface.base.SubstrateInterface.get_metadata_module` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_ميتاداتا_مودوليس` | `substrateinterface.base.SubstrateInterface.get_metadata_modules` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_ميتاداتا_يرورس` | `substrateinterface.base.SubstrateInterface.get_metadata_errors` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_ميتاداتا_يفينت` | `substrateinterface.base.SubstrateInterface.get_metadata_event` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_ميتاداتا_يفينتس` | `substrateinterface.base.SubstrateInterface.get_metadata_events` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_نوع_ديفينيتيون` | `substrateinterface.base.SubstrateInterface.get_type_definition` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_نوع_ريجيستري` | `substrateinterface.base.SubstrateInterface.get_type_registry` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_يفينتس` | `substrateinterface.base.SubstrateInterface.get_events` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جلب_يكسترينسيكس` | `substrateinterface.base.SubstrateInterface.get_extrinsics` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جينيرات_ستوراج_هاش` | `substrateinterface.base.SubstrateInterface.generate_storage_hash` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جينيرات_سيجناتور_بيلود` | `substrateinterface.base.SubstrateInterface.generate_signature_payload` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_جينيرات_مولتيسيج_اكاونت` | `substrateinterface.base.SubstrateInterface.generate_multisig_account` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_حدّث_نوع_ريجيستري_بريسيتس` | `substrateinterface.base.SubstrateInterface.update_type_registry_presets` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_ديبوج_ميساج` | `substrateinterface.base.SubstrateInterface.debug_message` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_ديكود_سكال` | `substrateinterface.base.SubstrateInterface.decode_scale` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_ربك_ريكويست` | `substrateinterface.base.SubstrateInterface.rpc_request` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_رونتيم_استدعاء` | `substrateinterface.base.SubstrateInterface.runtime_call` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_ريتريف_بيندينج_يكسترينسيكس` | `substrateinterface.base.SubstrateInterface.retrieve_pending_extrinsics` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_ريتريف_يكسترينسيك_حسب_هاش` | `substrateinterface.base.SubstrateInterface.retrieve_extrinsic_by_hash` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_ريتريف_يكسترينسيك_حسب_يدينتيفير` | `substrateinterface.base.SubstrateInterface.retrieve_extrinsic_by_identifier` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_ريجيستير_يكستينسيون` | `substrateinterface.base.SubstrateInterface.register_extension` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_ريلود_نوع_ريجيستري` | `substrateinterface.base.SubstrateInterface.reload_type_registry` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_س_58_ديكود` | `substrateinterface.base.SubstrateInterface.ss58_decode` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_س_58_ينكود` | `substrateinterface.base.SubstrateInterface.ss58_encode` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_سوبسكريب_بلوك_هيديرس` | `substrateinterface.base.SubstrateInterface.subscribe_block_headers` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_سوبسكريب_ستوراج` | `substrateinterface.base.SubstrateInterface.subscribe_storage` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_سوبميت_يكسترينسيك` | `substrateinterface.base.SubstrateInterface.submit_extrinsic` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_سوبورتس_ربك_ميثود` | `substrateinterface.base.SubstrateInterface.supports_rpc_method` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_سيرتش_بلوك_رقم` | `substrateinterface.base.SubstrateInterface.search_block_number` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_سيرياليز_ستوراج_عنصر` | `substrateinterface.base.SubstrateInterface.serialize_storage_item` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_سيرياليز_كونستانت` | `substrateinterface.base.SubstrateInterface.serialize_constant` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_سيرياليز_مودول_استدعاء` | `substrateinterface.base.SubstrateInterface.serialize_module_call` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_سيرياليز_مودول_خطأ` | `substrateinterface.base.SubstrateInterface.serialize_module_error` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_سيرياليز_مودول_يفينت` | `substrateinterface.base.SubstrateInterface.serialize_module_event` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_صفّي_يفينتس` | `substrateinterface.base.SubstrateInterface.filter_events` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_صفّي_يكسترينسيكس` | `substrateinterface.base.SubstrateInterface.filter_extrinsics` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_كومبوس_استدعاء` | `substrateinterface.base.SubstrateInterface.compose_call` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_كونفيرت_ستوراج_باراميتير` | `substrateinterface.base.SubstrateInterface.convert_storage_parameter` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_كونيكت_ويبسوكيت` | `substrateinterface.base.SubstrateInterface.connect_websocket` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_كويري` | `substrateinterface.base.SubstrateInterface.query` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_كويري_طبّق` | `substrateinterface.base.SubstrateInterface.query_map` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_كويري_مولتي` | `substrateinterface.base.SubstrateInterface.query_multi` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_هل_فاليد_س_58_ادريس` | `substrateinterface.base.SubstrateInterface.is_valid_ss58_address` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_يكستينسيون_استدعاء` | `substrateinterface.base.SubstrateInterface.extension_call` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_يمبليمينتس_سكالينفو` | `substrateinterface.base.SubstrateInterface.implements_scaleinfo` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_ينكود_سكال` | `substrateinterface.base.SubstrateInterface.encode_scale` | دالة |
| `سوبستراتينتيرفاك_أساس_سوبسترات_ينتيرفاك_ينيت_رونتيم` | `substrateinterface.base.SubstrateInterface.init_runtime` | دالة |
| `سوبستراتينتيرفاك_أساس_كويري_طبّق_نتيجة` | `substrateinterface.base.QueryMapResult` | دالة |
| `سوبستراتينتيرفاك_أساس_كويري_طبّق_نتيجة_ريتريف_التالي_باج` | `substrateinterface.base.QueryMapResult.retrieve_next_page` | دالة |
| `سوبستراتينتيرفاك_أساس_يكسترينسيك_ريسيبت` | `substrateinterface.base.ExtrinsicReceipt` | دالة |
| `سوبستراتينتيرفاك_أساس_يكسترينسيك_ريسيبت_إنشاء_فروم_يكسترينسيك_يدينتيفير` | `substrateinterface.base.ExtrinsicReceipt.create_from_extrinsic_identifier` | دالة |
| `سوبستراتينتيرفاك_أساس_يكسترينسيك_ريسيبت_بروسيس_يفينتس` | `substrateinterface.base.ExtrinsicReceipt.process_events` | دالة |
| `سوبستراتينتيرفاك_أساس_يكسترينسيك_ريسيبت_جلب` | `substrateinterface.base.ExtrinsicReceipt.get` | دالة |
| `سوبستراتينتيرفاك_أساس_يكسترينسيك_ريسيبت_جلب_يكسترينسيك_يدينتيفير` | `substrateinterface.base.ExtrinsicReceipt.get_extrinsic_identifier` | دالة |
| `سوبستراتينتيرفاك_أساس_يكسترينسيك_ريسيبت_ريتريف_يكسترينسيك` | `substrateinterface.base.ExtrinsicReceipt.retrieve_extrinsic` | دالة |
| `سوبستراتينتيرفاك_ترانسبورت_أساس_ترانسبورت_أساس` | `substrateinterface.transport.base.TransportBase` | دالة |
| `سوبستراتينتيرفاك_ترانسبورت_أساس_ترانسبورت_أساس_أغلق` | `substrateinterface.transport.base.TransportBase.close` | دالة |
| `سوبستراتينتيرفاك_ترانسبورت_أساس_ترانسبورت_أساس_ديبوج_ميساج` | `substrateinterface.transport.base.TransportBase.debug_message` | دالة |
| `سوبستراتينتيرفاك_ترانسبورت_أساس_ترانسبورت_أساس_ربك_ريكويست` | `substrateinterface.transport.base.TransportBase.rpc_request` | دالة |
| `سوبستراتينتيرفاك_ترانسبورت_أساس_قائمة_احذف_تكرار` | `substrateinterface.transport.base.list_remove_iter` | دالة |
| `سوبستراتينتيرفاك_ترانسبورت_سمولدوت_سمولدوت_ترانسبورت` | `substrateinterface.transport.smoldot.SmoldotTransport` | دالة |
| `سوبستراتينتيرفاك_ترانسبورت_سمولدوت_سمولدوت_ترانسبورت_ربك_ريكويست` | `substrateinterface.transport.smoldot.SmoldotTransport.rpc_request` | دالة |
| `سوبستراتينتيرفاك_ترانسبورت_هتب_هتب_ترانسبورت` | `substrateinterface.transport.http.HttpTransport` | دالة |
| `سوبستراتينتيرفاك_ترانسبورت_هتب_هتب_ترانسبورت_ربك_ريكويست` | `substrateinterface.transport.http.HttpTransport.rpc_request` | دالة |
| `سوبستراتينتيرفاك_ترانسبورت_ويبسوكيت_ويبسوكيت_ترانسبورت` | `substrateinterface.transport.websocket.WebsocketTransport` | دالة |
| `سوبستراتينتيرفاك_ترانسبورت_ويبسوكيت_ويبسوكيت_ترانسبورت_أغلق` | `substrateinterface.transport.websocket.WebsocketTransport.close` | دالة |
| `سوبستراتينتيرفاك_ترانسبورت_ويبسوكيت_ويبسوكيت_ترانسبورت_ربك_ريكويست` | `substrateinterface.transport.websocket.WebsocketTransport.rpc_request` | دالة |
| `سوبستراتينتيرفاك_ترانسبورت_ويبسوكيت_ويبسوكيت_ترانسبورت_كونيكت` | `substrateinterface.transport.websocket.WebsocketTransport.connect` | دالة |
| `سوبستراتينتيرفاك_ستوراج_ستوراج_مفتاح` | `substrateinterface.storage.StorageKey` | دالة |
| `سوبستراتينتيرفاك_ستوراج_ستوراج_مفتاح_إلى_هيكس` | `substrateinterface.storage.StorageKey.to_hex` | دالة |
| `سوبستراتينتيرفاك_ستوراج_ستوراج_مفتاح_إنشاء_فروم_بيانات` | `substrateinterface.storage.StorageKey.create_from_data` | دالة |
| `سوبستراتينتيرفاك_ستوراج_ستوراج_مفتاح_إنشاء_فروم_ستوراج_فونكتيون` | `substrateinterface.storage.StorageKey.create_from_storage_function` | دالة |
| `سوبستراتينتيرفاك_ستوراج_ستوراج_مفتاح_جينيرات` | `substrateinterface.storage.StorageKey.generate` | دالة |
| `سوبستراتينتيرفاك_ستوراج_ستوراج_مفتاح_ديكود_سكال_قيمة` | `substrateinterface.storage.StorageKey.decode_scale_value` | دالة |
| `سوبستراتينتيرفاك_ستوراج_ستوراج_مفتاح_كونفيرت_ستوراج_باراميتير` | `substrateinterface.storage.StorageKey.convert_storage_parameter` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_كود` | `substrateinterface.contracts.ContractCode` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_كود_إنشاء_فروم_كود_هاش` | `substrateinterface.contracts.ContractCode.create_from_code_hash` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_كود_إنشاء_فروم_كونتراكت_فيليس` | `substrateinterface.contracts.ContractCode.create_from_contract_files` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_كود_ديبلوي` | `substrateinterface.contracts.ContractCode.deploy` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_كود_وبلود_واسم` | `substrateinterface.contracts.ContractCode.upload_wasm` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_ميتاداتا` | `substrateinterface.contracts.ContractMetadata` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_ميتاداتا_إنشاء_فروم_ملف` | `substrateinterface.contracts.ContractMetadata.create_from_file` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_ميتاداتا_جلب_ريتورن_نوع_نص_فور_ميساج` | `substrateinterface.contracts.ContractMetadata.get_return_type_string_for_message` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_ميتاداتا_جلب_نوع_نص_فور_ميتاداتا_نوع` | `substrateinterface.contracts.ContractMetadata.get_type_string_for_metadata_type` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_ميتاداتا_جلب_يفينت_بيانات` | `substrateinterface.contracts.ContractMetadata.get_event_data` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_ميتاداتا_جلب_يفينت_يد_حسب_توبيك` | `substrateinterface.contracts.ContractMetadata.get_event_id_by_topic` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_ميتاداتا_جينيرات_كونستروكتور_بيانات` | `substrateinterface.contracts.ContractMetadata.generate_constructor_data` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_ميتاداتا_جينيرات_ميساج_بيانات` | `substrateinterface.contracts.ContractMetadata.generate_message_data` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_يفينت` | `substrateinterface.contracts.ContractEvent` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_يفينت_بروسيس` | `substrateinterface.contracts.ContractEvent.process` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_يفينت_بروسيس_ينكود` | `substrateinterface.contracts.ContractEvent.process_encode` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_يكسيكوتيون_ريسيبت` | `substrateinterface.contracts.ContractExecutionReceipt` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_يكسيكوتيون_ريسيبت_إنشاء_فروم_يكسترينسيك_ريسيبت` | `substrateinterface.contracts.ContractExecutionReceipt.create_from_extrinsic_receipt` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_يكسيكوتيون_ريسيبت_بروسيس_يفينتس` | `substrateinterface.contracts.ContractExecutionReceipt.process_events` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_ينستانك` | `substrateinterface.contracts.ContractInstance` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_ينستانك_إنشاء_فروم_ادريس` | `substrateinterface.contracts.ContractInstance.create_from_address` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_ينستانك_اقرأ` | `substrateinterface.contracts.ContractInstance.read` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_ينستانك_يكسيك` | `substrateinterface.contracts.ContractInstance.exec` | دالة |
| `سوبستراتينتيرفاك_كونتراكتس_كونتراكت_ينستانك_ينيت` | `substrateinterface.contracts.ContractInstance.init` | دالة |
| `سوبستراتينتيرفاك_كيبير_كيبير` | `substrateinterface.keypair.Keypair` | دالة |
| `سوبستراتينتيرفاك_كيبير_كيبير_إنشاء_فروم_بريفات_مفتاح` | `substrateinterface.keypair.Keypair.create_from_private_key` | دالة |
| `سوبستراتينتيرفاك_كيبير_كيبير_إنشاء_فروم_سيد` | `substrateinterface.keypair.Keypair.create_from_seed` | دالة |
| `سوبستراتينتيرفاك_كيبير_كيبير_إنشاء_فروم_منيمونيك` | `substrateinterface.keypair.Keypair.create_from_mnemonic` | دالة |
| `سوبستراتينتيرفاك_كيبير_كيبير_إنشاء_فروم_وري` | `substrateinterface.keypair.Keypair.create_from_uri` | دالة |
| `سوبستراتينتيرفاك_كيبير_كيبير_إنشاء_فروم_ينكريبتيد_جسون` | `substrateinterface.keypair.Keypair.create_from_encrypted_json` | دالة |
| `سوبستراتينتيرفاك_كيبير_كيبير_جينيرات_منيمونيك` | `substrateinterface.keypair.Keypair.generate_mnemonic` | دالة |
| `سوبستراتينتيرفاك_كيبير_كيبير_ديكريبت_ميساج` | `substrateinterface.keypair.Keypair.decrypt_message` | دالة |
| `سوبستراتينتيرفاك_كيبير_كيبير_سيجن` | `substrateinterface.keypair.Keypair.sign` | دالة |
| `سوبستراتينتيرفاك_كيبير_كيبير_فاليدات_منيمونيك` | `substrateinterface.keypair.Keypair.validate_mnemonic` | دالة |
| `سوبستراتينتيرفاك_كيبير_كيبير_فيريفي` | `substrateinterface.keypair.Keypair.verify` | دالة |
| `سوبستراتينتيرفاك_كيبير_كيبير_نوع` | `substrateinterface.keypair.KeypairType` | دالة |
| `سوبستراتينتيرفاك_كيبير_كيبير_يكسبورت_إلى_ينكريبتيد_جسون` | `substrateinterface.keypair.Keypair.export_to_encrypted_json` | دالة |
| `سوبستراتينتيرفاك_كيبير_كيبير_ينكريبت_ميساج` | `substrateinterface.keypair.Keypair.encrypt_message` | دالة |
| `سوبستراتينتيرفاك_كيبير_منيمونيك_لانجواج_كود` | `substrateinterface.keypair.MnemonicLanguageCode` | دالة |
| `سوبستراتينتيرفاك_مفتاح_ديريف_جونكتيون` | `substrateinterface.key.DeriveJunction` | دالة |
| `سوبستراتينتيرفاك_مفتاح_ديريف_جونكتيون_فروم_ديريف_مسار` | `substrateinterface.key.DeriveJunction.from_derive_path` | دالة |
| `سوبستراتينتيرفاك_مفتاح_يكستراكت_ديريف_مسار` | `substrateinterface.key.extract_derive_path` | دالة |
| `سوبستراتينتيرفاك_وتيلس_فيرسيون_صف` | `substrateinterface.utils.version_tuple` | دالة |
| `سوبستراتينتيرفاك_وتيلس_كاتشينج_بلوك_ديبيندينت_الأقل_حديثاً_ذاكرة_مؤقتة` | `substrateinterface.utils.caching.block_dependent_lru_cache` | دالة |
| `سوبستراتينتيرفاك_وتيلس_هاشير_بلاك_2_128` | `substrateinterface.utils.hasher.blake2_128` | دالة |
| `سوبستراتينتيرفاك_وتيلس_هاشير_بلاك_2_128_كونكات` | `substrateinterface.utils.hasher.blake2_128_concat` | دالة |
| `سوبستراتينتيرفاك_وتيلس_هاشير_بلاك_2_256` | `substrateinterface.utils.hasher.blake2_256` | دالة |
| `سوبستراتينتيرفاك_وتيلس_هاشير_تو_كس_64_كونكات` | `substrateinterface.utils.hasher.two_x64_concat` | دالة |
| `سوبستراتينتيرفاك_وتيلس_هاشير_كسكسه_128` | `substrateinterface.utils.hasher.xxh128` | دالة |
| `سوبستراتينتيرفاك_وتيلس_هاشير_كسكسه_64` | `substrateinterface.utils.hasher.xxh64` | دالة |
| `سوبستراتينتيرفاك_وتيلس_هاشير_يدينتيتي` | `substrateinterface.utils.hasher.identity` | دالة |
| `سوبستراتينتيرفاك_وتيلس_يكدسا_هيلبيرس_بارس_ديريفاتيون_مسار` | `substrateinterface.utils.ecdsa_helpers.parse_derivation_path` | دالة |
| `سوبستراتينتيرفاك_وتيلس_يكدسا_هيلبيرس_بوبليك_مفتاح` | `substrateinterface.utils.ecdsa_helpers.PublicKey` | دالة |
| `سوبستراتينتيرفاك_وتيلس_يكدسا_هيلبيرس_بوبليك_مفتاح_ادريس` | `substrateinterface.utils.ecdsa_helpers.PublicKey.address` | دالة |
| `سوبستراتينتيرفاك_وتيلس_يكدسا_هيلبيرس_بيب_39_سيد_إلى_بيب_32_ماستيرنود` | `substrateinterface.utils.ecdsa_helpers.bip39seed_to_bip32masternode` | دالة |
| `سوبستراتينتيرفاك_وتيلس_يكدسا_هيلبيرس_ديريف_بيب_32_تشيلدكي` | `substrateinterface.utils.ecdsa_helpers.derive_bip32childkey` | دالة |
| `سوبستراتينتيرفاك_وتيلس_يكدسا_هيلبيرس_منيمونيك_إلى_بيب_39_سيد` | `substrateinterface.utils.ecdsa_helpers.mnemonic_to_bip39seed` | دالة |
| `سوبستراتينتيرفاك_وتيلس_يكدسا_هيلبيرس_منيمونيك_إلى_يكدسا_بريفات_مفتاح` | `substrateinterface.utils.ecdsa_helpers.mnemonic_to_ecdsa_private_key` | دالة |
| `سوبستراتينتيرفاك_وتيلس_يكدسا_هيلبيرس_يكدسا_سيجن` | `substrateinterface.utils.ecdsa_helpers.ecdsa_sign` | دالة |
| `سوبستراتينتيرفاك_وتيلس_يكدسا_هيلبيرس_يكدسا_فيريفي` | `substrateinterface.utils.ecdsa_helpers.ecdsa_verify` | دالة |
| `سوبستراتينتيرفاك_وتيلس_ينكريبتيد_جسون_ديكود_بكس_8` | `substrateinterface.utils.encrypted_json.decode_pkcs8` | دالة |
| `سوبستراتينتيرفاك_وتيلس_ينكريبتيد_جسون_ديكود_زوج_فروم_ينكريبتيد_جسون` | `substrateinterface.utils.encrypted_json.decode_pair_from_encrypted_json` | دالة |
| `سوبستراتينتيرفاك_وتيلس_ينكريبتيد_جسون_ينكود_بكس_8` | `substrateinterface.utils.encrypted_json.encode_pkcs8` | دالة |
| `سوبستراتينتيرفاك_وتيلس_ينكريبتيد_جسون_ينكود_زوج` | `substrateinterface.utils.encrypted_json.encode_pair` | دالة |
| `سوبستراتينتيرفاك_يكستينسيونس_سوبسترات_نود_سيرتش_يكستينسيون` | `substrateinterface.extensions.SubstrateNodeSearchExtension` | دالة |
| `سوبستراتينتيرفاك_يكستينسيونس_سوبسترات_نود_يكستينسيون` | `substrateinterface.extensions.SubstrateNodeExtension` | دالة |
| `سوبستراتينتيرفاك_يكستينسيونس_سوبسترات_نود_يكستينسيون_جلب_بلوك_تيميستامب` | `substrateinterface.extensions.SubstrateNodeExtension.get_block_timestamp` | دالة |
| `سوبستراتينتيرفاك_يكستينسيونس_سوبسترات_نود_يكستينسيون_سيرتش_بلوك_رقم` | `substrateinterface.extensions.SubstrateNodeExtension.search_block_number` | دالة |
| `سوبستراتينتيرفاك_يكستينسيونس_سوبسترات_نود_يكستينسيون_صفّي_يفينتس` | `substrateinterface.extensions.SubstrateNodeExtension.filter_events` | دالة |
| `سوبستراتينتيرفاك_يكستينسيونس_سوبسترات_نود_يكستينسيون_صفّي_يكسترينسيكس` | `substrateinterface.extensions.SubstrateNodeExtension.filter_extrinsics` | دالة |
| `سوبستراتينتيرفاك_يكستينسيونس_سيرتش_يكستينسيون` | `substrateinterface.extensions.SearchExtension` | دالة |
| `سوبستراتينتيرفاك_يكستينسيونس_سيرتش_يكستينسيون_جلب_بلوك_تيميستامب` | `substrateinterface.extensions.SearchExtension.get_block_timestamp` | دالة |
| `سوبستراتينتيرفاك_يكستينسيونس_سيرتش_يكستينسيون_سيرتش_بلوك_رقم` | `substrateinterface.extensions.SearchExtension.search_block_number` | دالة |
| `سوبستراتينتيرفاك_يكستينسيونس_سيرتش_يكستينسيون_صفّي_يفينتس` | `substrateinterface.extensions.SearchExtension.filter_events` | دالة |
| `سوبستراتينتيرفاك_يكستينسيونس_سيرتش_يكستينسيون_صفّي_يكسترينسيكس` | `substrateinterface.extensions.SearchExtension.filter_extrinsics` | دالة |
| `سوبستراتينتيرفاك_يكستينسيونس_يكستينسيون` | `substrateinterface.extensions.Extension` | دالة |
| `سوبستراتينتيرفاك_يكستينسيونس_يكستينسيون_أغلق` | `substrateinterface.extensions.Extension.close` | دالة |
| `سوبستراتينتيرفاك_يكستينسيونس_يكستينسيون_ديبوج_ميساج` | `substrateinterface.extensions.Extension.debug_message` | دالة |
| `سوبستراتينتيرفاك_يكستينسيونس_يكستينسيون_ينيت` | `substrateinterface.extensions.Extension.init` | دالة |
| `سوبستراتينتيرفاك_يكسيبتيونس_بلوك_نوت_فاوند` | `substrateinterface.exceptions.BlockNotFound` | دالة |
| `سوبستراتينتيرفاك_يكسيبتيونس_ديبلوي_كونتراكت_فيليد_استثناء` | `substrateinterface.exceptions.DeployContractFailedException` | دالة |
| `سوبستراتينتيرفاك_يكسيبتيونس_ستوراج_فونكتيون_نوت_فاوند` | `substrateinterface.exceptions.StorageFunctionNotFound` | دالة |
| `سوبستراتينتيرفاك_يكسيبتيونس_سوبسترات_ريكويست_استثناء` | `substrateinterface.exceptions.SubstrateRequestException` | دالة |
| `سوبستراتينتيرفاك_يكسيبتيونس_كونتراكت_اقرأ_فيليد_استثناء` | `substrateinterface.exceptions.ContractReadFailedException` | دالة |
| `سوبستراتينتيرفاك_يكسيبتيونس_كونتراكت_ميتاداتا_بارس_استثناء` | `substrateinterface.exceptions.ContractMetadataParseException` | دالة |
| `سوبستراتينتيرفاك_يكسيبتيونس_كونتراكت_يكسيك_فيليد_استثناء` | `substrateinterface.exceptions.ContractExecFailedException` | دالة |
| `سوبستراتينتيرفاك_يكسيبتيونس_كونفيجوراتيون_خطأ` | `substrateinterface.exceptions.ConfigurationError` | دالة |
| `سوبستراتينتيرفاك_يكسيبتيونس_يكسترينسيك_فيليد_استثناء` | `substrateinterface.exceptions.ExtrinsicFailedException` | دالة |
| `سوبستراتينتيرفاك_يكسيبتيونس_يكسترينسيك_نوت_فاوند` | `substrateinterface.exceptions.ExtrinsicNotFound` | دالة |
| `سوبستراتينتيرفاك_يكسيبتيونس_يكستينسيون_استدعاء_نوت_فاوند` | `substrateinterface.exceptions.ExtensionCallNotFound` | دالة |
| `سوبستراتينتيرفاك_ينتيرفاسيس_يكستينسيون_ينتيرفاك` | `substrateinterface.interfaces.ExtensionInterface` | دالة |
| `سوبستراتينتيرفاك_ينتيرفاسيس_يكستينسيون_ينتيرفاك_استدعاء` | `substrateinterface.interfaces.ExtensionInterface.call` | دالة |
| `سوبستراتينتيرفاك_ينتيرفاسيس_يكستينسيون_ينتيرفاك_جلب_يكستينسيون_كالابل` | `substrateinterface.interfaces.ExtensionInterface.get_extension_callable` | دالة |
| `سوبستراتينتيرفاك_ينتيرفاسيس_يكستينسيون_ينتيرفاك_ريجيستير` | `substrateinterface.interfaces.ExtensionInterface.register` | دالة |
| `سوبستراتينتيرفاك_ينتيرفاسيس_يكستينسيون_ينتيرفاك_ونريجيستير_كل` | `substrateinterface.interfaces.ExtensionInterface.unregister_all` | دالة |
| `سوبستراتينتيرفاك_أساس_DEV_فراس` | `substrateinterface.base.DEV_PHRASE` | ثابت |
| `سوبستراتينتيرفاك_أساس_ستوراج_HASH_سيستيم_يفينتس` | `substrateinterface.base.STORAGE_HASH_SYSTEM_EVENTS` | ثابت |
| `سوبستراتينتيرفاك_أساس_ستوراج_HASH_سيستيم_يفينتس_V9` | `substrateinterface.base.STORAGE_HASH_SYSTEM_EVENTS_V9` | ثابت |
| `سوبستراتينتيرفاك_كونستانتس_DEV_فراس` | `substrateinterface.constants.DEV_PHRASE` | ثابت |
| `سوبستراتينتيرفاك_كونستانتس_ستوراج_HASH_سيستيم_يفينتس` | `substrateinterface.constants.STORAGE_HASH_SYSTEM_EVENTS` | ثابت |
| `سوبستراتينتيرفاك_كونستانتس_ستوراج_HASH_سيستيم_يفينتس_V9` | `substrateinterface.constants.STORAGE_HASH_SYSTEM_EVENTS_V9` | ثابت |
| `سوبستراتينتيرفاك_كيبير_DEV_فراس` | `substrateinterface.keypair.DEV_PHRASE` | ثابت |
| `سوبستراتينتيرفاك_كيبير_كيبير_نوع_ECDSA` | `substrateinterface.keypair.KeypairType.ECDSA` | ثابت |
| `سوبستراتينتيرفاك_كيبير_كيبير_نوع_سر2519` | `substrateinterface.keypair.KeypairType.SR25519` | ثابت |
| `سوبستراتينتيرفاك_كيبير_كيبير_نوع_يد2519` | `substrateinterface.keypair.KeypairType.ED25519` | ثابت |
| `سوبستراتينتيرفاك_كيبير_منيمونيك_لانجواج_كود_تشينيس_تراديتيونال` | `substrateinterface.keypair.MnemonicLanguageCode.CHINESE_TRADITIONAL` | ثابت |
| `سوبستراتينتيرفاك_كيبير_منيمونيك_لانجواج_كود_تشينيس_سيمبليفيد` | `substrateinterface.keypair.MnemonicLanguageCode.CHINESE_SIMPLIFIED` | ثابت |
| `سوبستراتينتيرفاك_كيبير_منيمونيك_لانجواج_كود_جابانيس` | `substrateinterface.keypair.MnemonicLanguageCode.JAPANESE` | ثابت |
| `سوبستراتينتيرفاك_كيبير_منيمونيك_لانجواج_كود_سبانيش` | `substrateinterface.keypair.MnemonicLanguageCode.SPANISH` | ثابت |
| `سوبستراتينتيرفاك_كيبير_منيمونيك_لانجواج_كود_فرينتش` | `substrateinterface.keypair.MnemonicLanguageCode.FRENCH` | ثابت |
| `سوبستراتينتيرفاك_كيبير_منيمونيك_لانجواج_كود_كورين` | `substrateinterface.keypair.MnemonicLanguageCode.KOREAN` | ثابت |
| `سوبستراتينتيرفاك_كيبير_منيمونيك_لانجواج_كود_يتاليان` | `substrateinterface.keypair.MnemonicLanguageCode.ITALIAN` | ثابت |
| `سوبستراتينتيرفاك_كيبير_منيمونيك_لانجواج_كود_ينجليش` | `substrateinterface.keypair.MnemonicLanguageCode.ENGLISH` | ثابت |
| `سوبستراتينتيرفاك_مفتاح_RE_جونكتيون` | `substrateinterface.key.RE_JUNCTION` | ثابت |
| `سوبستراتينتيرفاك_مفتاح_جونكتيون_ID_LEN` | `substrateinterface.key.JUNCTION_ID_LEN` | ثابت |
| `سوبستراتينتيرفاك_وتيلس_يكدسا_هيلبيرس_BIP32_SEED_موديفير` | `substrateinterface.utils.ecdsa_helpers.BIP32_SEED_MODIFIER` | ثابت |
| `سوبستراتينتيرفاك_وتيلس_يكدسا_هيلبيرس_BIP32_بريفديف` | `substrateinterface.utils.ecdsa_helpers.BIP32_PRIVDEV` | ثابت |
| `سوبستراتينتيرفاك_وتيلس_يكدسا_هيلبيرس_BIP39_SALT_موديفير` | `substrateinterface.utils.ecdsa_helpers.BIP39_SALT_MODIFIER` | ثابت |
| `سوبستراتينتيرفاك_وتيلس_يكدسا_هيلبيرس_BIP39_بكدف2_راوندس` | `substrateinterface.utils.ecdsa_helpers.BIP39_PBKDF2_ROUNDS` | ثابت |
| `سوبستراتينتيرفاك_وتيلس_يكدسا_هيلبيرس_ETH_ديريفاتيون_PATH` | `substrateinterface.utils.ecdsa_helpers.ETH_DERIVATION_PATH` | ثابت |
| `سوبستراتينتيرفاك_وتيلس_ينكريبتيد_جسون_NONCE_طول` | `substrateinterface.utils.encrypted_json.NONCE_LENGTH` | ثابت |
| `سوبستراتينتيرفاك_وتيلس_ينكريبتيد_جسون_PKCS8_ديفيدير` | `substrateinterface.utils.encrypted_json.PKCS8_DIVIDER` | ثابت |
| `سوبستراتينتيرفاك_وتيلس_ينكريبتيد_جسون_PKCS8_هيدير` | `substrateinterface.utils.encrypted_json.PKCS8_HEADER` | ثابت |
| `سوبستراتينتيرفاك_وتيلس_ينكريبتيد_جسون_PUB_طول` | `substrateinterface.utils.encrypted_json.PUB_LENGTH` | ثابت |
| `سوبستراتينتيرفاك_وتيلس_ينكريبتيد_جسون_SALT_طول` | `substrateinterface.utils.encrypted_json.SALT_LENGTH` | ثابت |
| `سوبستراتينتيرفاك_وتيلس_ينكريبتيد_جسون_SEC_طول` | `substrateinterface.utils.encrypted_json.SEC_LENGTH` | ثابت |
| `سوبستراتينتيرفاك_وتيلس_ينكريبتيد_جسون_SEED_طول` | `substrateinterface.utils.encrypted_json.SEED_LENGTH` | ثابت |
| `سوبستراتينتيرفاك_وتيلس_ينكريبتيد_جسون_سكريبت_N` | `substrateinterface.utils.encrypted_json.SCRYPT_N` | ثابت |
| `سوبستراتينتيرفاك_وتيلس_ينكريبتيد_جسون_سكريبت_P` | `substrateinterface.utils.encrypted_json.SCRYPT_P` | ثابت |
| `سوبستراتينتيرفاك_وتيلس_ينكريبتيد_جسون_سكريبت_R` | `substrateinterface.utils.encrypted_json.SCRYPT_R` | ثابت |
| `سوبستراتينتيرفاك_وتيلس_ينكريبتيد_جسون_سكريبت_طول` | `substrateinterface.utils.encrypted_json.SCRYPT_LENGTH` | ثابت |
| `سوبستراتينتيرفاك_يكستينسيونس_TYPE_تشيكينج` | `substrateinterface.extensions.TYPE_CHECKING` | ثابت |
