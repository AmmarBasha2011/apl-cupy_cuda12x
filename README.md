# مكتبة cupy_cuda12x للغة APL

مكتبة cupy للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `cupy`.

## التثبيت

```
عمار مكتبة تحميل cupy_cuda12x
```

أو من داخل مشروعك:

```apl
استورد cupy
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `cupy`، فلازم تكون متسطبة:

```
pip install cupy-cuda12x
```

## الكلمات اللي بتضيفها

**262 عنصراً عربياً** (الدوال: 210، الثوابت: 52).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `كوبي_أساس_ريبر` | `cupy.base_repr` | دالة |
| `كوبي_اسنومبي` | `cupy.asnumpy` | دالة |
| `كوبي_بيناري_ريبر` | `cupy.binary_repr` | دالة |
| `كوبي_جد_كومون_نوع` | `cupy.find_common_type` | دالة |
| `كوبي_جلب_اري_مودول` | `cupy.get_array_module` | دالة |
| `كوبي_جلب_اري_وراب` | `cupy.get_array_wrap` | دالة |
| `كوبي_جلب_افتراضي_بينيد_ميموري_بول` | `cupy.get_default_pinned_memory_pool` | دالة |
| `كوبي_جلب_افتراضي_ميموري_بول` | `cupy.get_default_memory_pool` | دالة |
| `كوبي_ديسب` | `cupy.disp` | دالة |
| `كوبي_ساف_يفال` | `cupy.safe_eval` | دالة |
| `كوبي_سكتيب_2_حرف` | `cupy.sctype2char` | دالة |
| `كوبي_شو_إعداد` | `cupy.show_config` | دالة |
| `كوبي_ضبط_نص_فونكتيون` | `cupy.set_string_function` | دالة |
| `كوبي_عشوائي_افتراضي_رنج` | `cupy.random.default_rng` | دالة |
| `كوبي_عشوائي_بايتات` | `cupy.random.bytes` | دالة |
| `كوبي_كان_كاست` | `cupy.can_cast` | دالة |
| `كوبي_كثير_حدود_بوليوتيلس_اس_سيريس` | `cupy.polynomial.polyutils.as_series` | دالة |
| `كوبي_كثير_حدود_بوليوتيلس_تريمسيق` | `cupy.polynomial.polyutils.trimseq` | دالة |
| `كوبي_كثير_حدود_بوليوتيلس_تريمكويف` | `cupy.polynomial.polyutils.trimcoef` | دالة |
| `كوبي_كثير_حدود_كثير_حدود_بوليفال` | `cupy.polynomial.polynomial.polyval` | دالة |
| `كوبي_كثير_حدود_كثير_حدود_بوليفالفرومروتس` | `cupy.polynomial.polynomial.polyvalfromroots` | دالة |
| `كوبي_كثير_حدود_كثير_حدود_بوليفاندير` | `cupy.polynomial.polynomial.polyvander` | دالة |
| `كوبي_كثير_حدود_كثير_حدود_بوليكومبانيون` | `cupy.polynomial.polynomial.polycompanion` | دالة |
| `كوبي_كودا_بروفيل` | `cupy.cuda.profile` | دالة |
| `كوبي_كودا_بينيد_ميموري_الوك_بينيد_ميموري` | `cupy.cuda.pinned_memory.alloc_pinned_memory` | دالة |
| `كوبي_كودا_بينيد_ميموري_بوليد_بينيد_ميموري` | `cupy.cuda.pinned_memory.PooledPinnedMemory` | دالة |
| `كوبي_كودا_بينيد_ميموري_بوليد_بينيد_ميموري_فري` | `cupy.cuda.pinned_memory.PooledPinnedMemory.free` | دالة |
| `كوبي_كودا_بينيد_ميموري_بينيد_ميموري` | `cupy.cuda.pinned_memory.PinnedMemory` | دالة |
| `كوبي_كودا_بينيد_ميموري_بينيد_ميموري_بول` | `cupy.cuda.pinned_memory.PinnedMemoryPool` | دالة |
| `كوبي_كودا_بينيد_ميموري_بينيد_ميموري_بول_فري_كل_بلوكس` | `cupy.cuda.pinned_memory.PinnedMemoryPool.free_all_blocks` | دالة |
| `كوبي_كودا_بينيد_ميموري_بينيد_ميموري_بول_مالوك` | `cupy.cuda.pinned_memory.PinnedMemoryPool.malloc` | دالة |
| `كوبي_كودا_بينيد_ميموري_بينيد_ميموري_بول_ن_فري_بلوكس` | `cupy.cuda.pinned_memory.PinnedMemoryPool.n_free_blocks` | دالة |
| `كوبي_كودا_بينيد_ميموري_بينيد_ميموري_بوينتير` | `cupy.cuda.pinned_memory.PinnedMemoryPointer` | دالة |
| `كوبي_كودا_بينيد_ميموري_بينيد_ميموري_بوينتير_حجم` | `cupy.cuda.pinned_memory.PinnedMemoryPointer.size` | دالة |
| `كوبي_كودا_بينيد_ميموري_ضبط_بينيد_ميموري_الوكاتور` | `cupy.cuda.pinned_memory.set_pinned_memory_allocator` | دالة |
| `كوبي_كودا_بينيد_ميموري_هل_ميموري_بينيد` | `cupy.cuda.pinned_memory.is_memory_pinned` | دالة |
| `كوبي_كودا_تدفق_تدفق` | `cupy.cuda.stream.Stream` | دالة |
| `كوبي_كودا_تدفق_تدفق_فروم_يكستيرنال` | `cupy.cuda.stream.Stream.from_external` | دالة |
| `كوبي_كودا_تدفق_جلب_كورينت_تدفق` | `cupy.cuda.stream.get_current_stream` | دالة |
| `كوبي_كودا_تدفق_جلب_منقضي_وقت` | `cupy.cuda.stream.get_elapsed_time` | دالة |
| `كوبي_كودا_تدفق_يفينت` | `cupy.cuda.stream.Event` | دالة |
| `كوبي_كودا_تدفق_يفينت_ريكورد` | `cupy.cuda.stream.Event.record` | دالة |
| `كوبي_كودا_تدفق_يفينت_سينتشرونيز` | `cupy.cuda.stream.Event.synchronize` | دالة |
| `كوبي_كودا_تدفق_يكستيرنال_تدفق` | `cupy.cuda.stream.ExternalStream` | دالة |
| `كوبي_كودا_تيكستور_CUD_اري` | `cupy.cuda.texture.CUDAarray` | دالة |
| `كوبي_كودا_تيكستور_CUD_اري_انسخ_إلى` | `cupy.cuda.texture.CUDAarray.copy_to` | دالة |
| `كوبي_كودا_تيكستور_CUD_اري_انسخ_فروم` | `cupy.cuda.texture.CUDAarray.copy_from` | دالة |
| `كوبي_كودا_تيكستور_تشانيل_فورمات_ديسكريبتور` | `cupy.cuda.texture.ChannelFormatDescriptor` | دالة |
| `كوبي_كودا_تيكستور_تشانيل_فورمات_ديسكريبتور_جلب_تشانيل_فورمات` | `cupy.cuda.texture.ChannelFormatDescriptor.get_channel_format` | دالة |
| `كوبي_كودا_تيكستور_تيكستور_ديسكريبتور` | `cupy.cuda.texture.TextureDescriptor` | دالة |
| `كوبي_كودا_تيكستور_تيكستور_ديسكريبتور_جلب_تيكستور_ديسك` | `cupy.cuda.texture.TextureDescriptor.get_texture_desc` | دالة |
| `كوبي_كودا_تيكستور_تيكستور_وبجيكت` | `cupy.cuda.texture.TextureObject` | دالة |
| `كوبي_كودا_تيكستور_ريساورك_ديسكريبتور` | `cupy.cuda.texture.ResourceDescriptor` | دالة |
| `كوبي_كودا_تيكستور_ريساورك_ديسكريبتور_جلب_ريساورك_ديسك` | `cupy.cuda.texture.ResourceDescriptor.get_resource_desc` | دالة |
| `كوبي_كودا_تيكستور_سورفاك_وبجيكت` | `cupy.cuda.texture.SurfaceObject` | دالة |
| `كوبي_كودا_ثروست_ارجسورت` | `cupy.cuda.thrust.argsort` | دالة |
| `كوبي_كودا_ثروست_جلب_بويلد_فيرسيون` | `cupy.cuda.thrust.get_build_version` | دالة |
| `كوبي_كودا_ثروست_رتّب` | `cupy.cuda.thrust.sort` | دالة |
| `كوبي_كودا_ثروست_ليكسورت` | `cupy.cuda.thrust.lexsort` | دالة |
| `كوبي_كودا_جراف_جراف` | `cupy.cuda.graph.Graph` | دالة |
| `كوبي_كودا_جراف_جراف_ديبوج_دوت_نص` | `cupy.cuda.graph.Graph.debug_dot_str` | دالة |
| `كوبي_كودا_جراف_جراف_لاونتش` | `cupy.cuda.graph.Graph.launch` | دالة |
| `كوبي_كودا_جراف_جراف_وبلود` | `cupy.cuda.graph.Graph.upload` | دالة |
| `كوبي_كودا_جلب_لوكال_رونتيم_فيرسيون` | `cupy.cuda.get_local_runtime_version` | دالة |
| `كوبي_كودا_ديفيك_جلب_ديفيك_يد` | `cupy.cuda.device.get_device_id` | دالة |
| `كوبي_كودا_ديفيك_جلب_كوبلاس_هاندل` | `cupy.cuda.device.get_cublas_handle` | دالة |
| `كوبي_كودا_ديفيك_جلب_كوتينسور_هاندل` | `cupy.cuda.device.get_cutensor_handle` | دالة |
| `كوبي_كودا_ديفيك_جلب_كوسبارس_هاندل` | `cupy.cuda.device.get_cusparse_handle` | دالة |
| `كوبي_كودا_ديفيك_جلب_كوسولفير_سب_هاندل` | `cupy.cuda.device.get_cusolver_sp_handle` | دالة |
| `كوبي_كودا_ديفيك_جلب_كوسولفير_هاندل` | `cupy.cuda.device.get_cusolver_handle` | دالة |
| `كوبي_كودا_ديفيك_جلب_كومبوت_كابابيليتي` | `cupy.cuda.device.get_compute_capability` | دالة |
| `كوبي_كودا_ديفيك_ديفيك` | `cupy.cuda.device.Device` | دالة |
| `كوبي_كودا_ديفيك_ديفيك_سينتشرونيز` | `cupy.cuda.device.Device.synchronize` | دالة |
| `كوبي_كودا_ديفيك_ديفيك_فروم_بسي_بوس_يد` | `cupy.cuda.device.Device.from_pci_bus_id` | دالة |
| `كوبي_كودا_ديفيك_ديفيك_وس` | `cupy.cuda.device.Device.use` | دالة |
| `كوبي_كودا_ديفيك_فروم_بوينتير` | `cupy.cuda.device.from_pointer` | دالة |
| `كوبي_كودا_ديفيك_هاندل` | `cupy.cuda.device.Handle` | دالة |
| `كوبي_كودا_فونكتيون_CU_صحيح_أقصى` | `cupy.cuda.function.CUIntMax` | دالة |
| `كوبي_كودا_فونكتيون_C_بوينتير` | `cupy.cuda.function.CPointer` | دالة |
| `كوبي_كودا_فونكتيون_C_نومبي_اري` | `cupy.cuda.function.CNumpyArray` | دالة |
| `كوبي_كودا_فونكتيون_C_ينتبتر` | `cupy.cuda.function.CIntptr` | دالة |
| `كوبي_كودا_فونكتيون_فونكتيون` | `cupy.cuda.function.Function` | دالة |
| `كوبي_كودا_فونكتيون_فونكتيون_لينير_لاونتش` | `cupy.cuda.function.Function.linear_launch` | دالة |
| `كوبي_كودا_فونكتيون_لينك_حالة` | `cupy.cuda.function.LinkState` | دالة |
| `كوبي_كودا_فونكتيون_لينك_حالة_أضف_بتر_بيانات` | `cupy.cuda.function.LinkState.add_ptr_data` | دالة |
| `كوبي_كودا_فونكتيون_لينك_حالة_أضف_بتر_ملف` | `cupy.cuda.function.LinkState.add_ptr_file` | دالة |
| `كوبي_كودا_فونكتيون_لينك_حالة_كومبليت` | `cupy.cuda.function.LinkState.complete` | دالة |
| `كوبي_كودا_فونكتيون_مودول` | `cupy.cuda.function.Module` | دالة |
| `كوبي_كودا_فونكتيون_مودول_جلب_جلوبال_فار` | `cupy.cuda.function.Module.get_global_var` | دالة |
| `كوبي_كودا_فونكتيون_مودول_جلب_فونكتيون` | `cupy.cuda.function.Module.get_function` | دالة |
| `كوبي_كودا_فونكتيون_مودول_حمّل` | `cupy.cuda.function.Module.load` | دالة |
| `كوبي_كودا_فونكتيون_مودول_حمّل_ملف` | `cupy.cuda.function.Module.load_file` | دالة |
| `كوبي_كودا_كوب_جلب_بويلد_فيرسيون` | `cupy.cuda.cub.get_build_version` | دالة |
| `كوبي_كودا_كوب_ديفيك_ريدوك` | `cupy.cuda.cub.device_reduce` | دالة |
| `كوبي_كودا_كوب_ديفيك_سكان` | `cupy.cuda.cub.device_scan` | دالة |
| `كوبي_كودا_كوب_ديفيك_سيجمينتيد_ريدوك` | `cupy.cuda.cub.device_segmented_reduce` | دالة |
| `كوبي_كودا_كوب_ديفيك_هيستوجرام` | `cupy.cuda.cub.device_histogram` | دالة |
| `كوبي_كودا_كوب_كوب_ريدوكتيون` | `cupy.cuda.cub.cub_reduction` | دالة |
| `كوبي_كودا_كوب_كوب_سكان` | `cupy.cuda.cub.cub_scan` | دالة |
| `كوبي_كودا_كوب_كوب_هيستوجرام` | `cupy.cuda.cub.cub_histogram` | دالة |
| `كوبي_كودا_كوب_كوبي_كوب_وب` | `cupy.cuda.cub.cupy_cub_op` | دالة |
| `كوبي_كودا_كومبيلير_HIPCC_استثناء` | `cupy.cuda.compiler.HIPCCException` | دالة |
| `كوبي_كودا_كومبيلير_NVCC_استثناء` | `cupy.cuda.compiler.NVCCException` | دالة |
| `كوبي_كودا_كومبيلير_جيتيفي_استثناء` | `cupy.cuda.compiler.JitifyException` | دالة |
| `كوبي_كودا_كومبيلير_كومبيل_استثناء` | `cupy.cuda.compiler.CompileException` | دالة |
| `كوبي_كودا_كومبيلير_كومبيل_استثناء_جلب_ميساج` | `cupy.cuda.compiler.CompileException.get_message` | دالة |
| `كوبي_كودا_كومبيلير_كومبيل_استثناء_فرّغ` | `cupy.cuda.compiler.CompileException.dump` | دالة |
| `كوبي_كودا_كومبيلير_كومبيل_وسينج_نفرتك` | `cupy.cuda.compiler.compile_using_nvrtc` | دالة |
| `كوبي_كودا_كومبيلير_كومبيل_وسينج_نفك` | `cupy.cuda.compiler.compile_using_nvcc` | دالة |
| `كوبي_كودا_كومبيلير_كومبيل_وسينج_هيبك` | `cupy.cuda.compiler.compile_using_hipcc` | دالة |
| `كوبي_كودا_كومبيلير_هل_فاليد_كيرنيل_اسم` | `cupy.cuda.compiler.is_valid_kernel_name` | دالة |
| `كوبي_كودا_ميموري_C_فونكتيون_الوكاتور` | `cupy.cuda.memory.CFunctionAllocator` | دالة |
| `كوبي_كودا_ميموري_C_فونكتيون_الوكاتور_مالوك` | `cupy.cuda.memory.CFunctionAllocator.malloc` | دالة |
| `كوبي_كودا_ميموري_C_فونكتيون_الوكاتور_ميموري` | `cupy.cuda.memory.CFunctionAllocatorMemory` | دالة |
| `كوبي_كودا_ميموري_أساس_ميموري` | `cupy.cuda.memory.BaseMemory` | دالة |
| `كوبي_كودا_ميموري_الوك` | `cupy.cuda.memory.alloc` | دالة |
| `كوبي_كودا_ميموري_اوت_من_ميموري_خطأ` | `cupy.cuda.memory.OutOfMemoryError` | دالة |
| `كوبي_كودا_ميموري_بوليد_ميموري` | `cupy.cuda.memory.PooledMemory` | دالة |
| `كوبي_كودا_ميموري_بوليد_ميموري_فري` | `cupy.cuda.memory.PooledMemory.free` | دالة |
| `كوبي_كودا_ميموري_بيثون_فونكتيون_الوكاتور` | `cupy.cuda.memory.PythonFunctionAllocator` | دالة |
| `كوبي_كودا_ميموري_بيثون_فونكتيون_الوكاتور_مالوك` | `cupy.cuda.memory.PythonFunctionAllocator.malloc` | دالة |
| `كوبي_كودا_ميموري_بيثون_فونكتيون_الوكاتور_ميموري` | `cupy.cuda.memory.PythonFunctionAllocatorMemory` | دالة |
| `كوبي_كودا_ميموري_جلب_الوكاتور` | `cupy.cuda.memory.get_allocator` | دالة |
| `كوبي_كودا_ميموري_سيستيم_ميموري` | `cupy.cuda.memory.SystemMemory` | دالة |
| `كوبي_كودا_ميموري_سيستيم_ميموري_ادفيس` | `cupy.cuda.memory.SystemMemory.advise` | دالة |
| `كوبي_كودا_ميموري_سيستيم_ميموري_بريفيتش` | `cupy.cuda.memory.SystemMemory.prefetch` | دالة |
| `كوبي_كودا_ميموري_سينجل_ديفيك_ميموري_بول` | `cupy.cuda.memory.SingleDeviceMemoryPool` | دالة |
| `كوبي_كودا_ميموري_سينجل_ديفيك_ميموري_بول_إجمالي_بايتات` | `cupy.cuda.memory.SingleDeviceMemoryPool.total_bytes` | دالة |
| `كوبي_كودا_ميموري_سينجل_ديفيك_ميموري_بول_جلب_حد` | `cupy.cuda.memory.SingleDeviceMemoryPool.get_limit` | دالة |
| `كوبي_كودا_ميموري_سينجل_ديفيك_ميموري_بول_ضبط_حد` | `cupy.cuda.memory.SingleDeviceMemoryPool.set_limit` | دالة |
| `كوبي_كودا_ميموري_سينجل_ديفيك_ميموري_بول_فري_بايتات` | `cupy.cuda.memory.SingleDeviceMemoryPool.free_bytes` | دالة |
| `كوبي_كودا_ميموري_سينجل_ديفيك_ميموري_بول_فري_كل_بلوكس` | `cupy.cuda.memory.SingleDeviceMemoryPool.free_all_blocks` | دالة |
| `كوبي_كودا_ميموري_سينجل_ديفيك_ميموري_بول_فري_كل_فري` | `cupy.cuda.memory.SingleDeviceMemoryPool.free_all_free` | دالة |
| `كوبي_كودا_ميموري_سينجل_ديفيك_ميموري_بول_مالوك` | `cupy.cuda.memory.SingleDeviceMemoryPool.malloc` | دالة |
| `كوبي_كودا_ميموري_سينجل_ديفيك_ميموري_بول_ن_فري_بلوكس` | `cupy.cuda.memory.SingleDeviceMemoryPool.n_free_blocks` | دالة |
| `كوبي_كودا_ميموري_سينجل_ديفيك_ميموري_بول_وسيد_بايتات` | `cupy.cuda.memory.SingleDeviceMemoryPool.used_bytes` | دالة |
| `كوبي_كودا_ميموري_ضبط_الوكاتور` | `cupy.cuda.memory.set_allocator` | دالة |
| `كوبي_كودا_ميموري_مالوك_اسينك` | `cupy.cuda.memory.malloc_async` | دالة |
| `كوبي_كودا_ميموري_مالوك_سيستيم` | `cupy.cuda.memory.malloc_system` | دالة |
| `كوبي_كودا_ميموري_مالوك_ماناجيد` | `cupy.cuda.memory.malloc_managed` | دالة |
| `كوبي_كودا_ميموري_ماناجيد_ميموري` | `cupy.cuda.memory.ManagedMemory` | دالة |
| `كوبي_كودا_ميموري_ماناجيد_ميموري_ادفيس` | `cupy.cuda.memory.ManagedMemory.advise` | دالة |
| `كوبي_كودا_ميموري_ماناجيد_ميموري_بريفيتش` | `cupy.cuda.memory.ManagedMemory.prefetch` | دالة |
| `كوبي_كودا_ميموري_ميموري` | `cupy.cuda.memory.Memory` | دالة |
| `كوبي_كودا_ميموري_ميموري_اسينك` | `cupy.cuda.memory.MemoryAsync` | دالة |
| `كوبي_كودا_ميموري_ميموري_اسينك_بول` | `cupy.cuda.memory.MemoryAsyncPool` | دالة |
| `كوبي_كودا_ميموري_ميموري_اسينك_بول_إجمالي_بايتات` | `cupy.cuda.memory.MemoryAsyncPool.total_bytes` | دالة |
| `كوبي_كودا_ميموري_ميموري_اسينك_بول_جلب_حد` | `cupy.cuda.memory.MemoryAsyncPool.get_limit` | دالة |
| `كوبي_كودا_ميموري_ميموري_اسينك_بول_ضبط_حد` | `cupy.cuda.memory.MemoryAsyncPool.set_limit` | دالة |
| `كوبي_كودا_ميموري_ميموري_اسينك_بول_فري_بايتات` | `cupy.cuda.memory.MemoryAsyncPool.free_bytes` | دالة |
| `كوبي_كودا_ميموري_ميموري_اسينك_بول_فري_كل_بلوكس` | `cupy.cuda.memory.MemoryAsyncPool.free_all_blocks` | دالة |
| `كوبي_كودا_ميموري_ميموري_اسينك_بول_مالوك` | `cupy.cuda.memory.MemoryAsyncPool.malloc` | دالة |
| `كوبي_كودا_ميموري_ميموري_اسينك_بول_ن_فري_بلوكس` | `cupy.cuda.memory.MemoryAsyncPool.n_free_blocks` | دالة |
| `كوبي_كودا_ميموري_ميموري_اسينك_بول_وسيد_بايتات` | `cupy.cuda.memory.MemoryAsyncPool.used_bytes` | دالة |
| `كوبي_كودا_ميموري_ميموري_بول` | `cupy.cuda.memory.MemoryPool` | دالة |
| `كوبي_كودا_ميموري_ميموري_بول_إجمالي_بايتات` | `cupy.cuda.memory.MemoryPool.total_bytes` | دالة |
| `كوبي_كودا_ميموري_ميموري_بول_جلب_حد` | `cupy.cuda.memory.MemoryPool.get_limit` | دالة |
| `كوبي_كودا_ميموري_ميموري_بول_ضبط_حد` | `cupy.cuda.memory.MemoryPool.set_limit` | دالة |
| `كوبي_كودا_ميموري_ميموري_بول_فري_بايتات` | `cupy.cuda.memory.MemoryPool.free_bytes` | دالة |
| `كوبي_كودا_ميموري_ميموري_بول_فري_كل_بلوكس` | `cupy.cuda.memory.MemoryPool.free_all_blocks` | دالة |
| `كوبي_كودا_ميموري_ميموري_بول_فري_كل_فري` | `cupy.cuda.memory.MemoryPool.free_all_free` | دالة |
| `كوبي_كودا_ميموري_ميموري_بول_مالوك` | `cupy.cuda.memory.MemoryPool.malloc` | دالة |
| `كوبي_كودا_ميموري_ميموري_بول_ن_فري_بلوكس` | `cupy.cuda.memory.MemoryPool.n_free_blocks` | دالة |
| `كوبي_كودا_ميموري_ميموري_بول_وسيد_بايتات` | `cupy.cuda.memory.MemoryPool.used_bytes` | دالة |
| `كوبي_كودا_ميموري_ميموري_بوينتير` | `cupy.cuda.memory.MemoryPointer` | دالة |
| `كوبي_كودا_ميموري_ميموري_بوينتير_انسخ_إلى_هوست` | `cupy.cuda.memory.MemoryPointer.copy_to_host` | دالة |
| `كوبي_كودا_ميموري_ميموري_بوينتير_انسخ_إلى_هوست_اسينك` | `cupy.cuda.memory.MemoryPointer.copy_to_host_async` | دالة |
| `كوبي_كودا_ميموري_ميموري_بوينتير_انسخ_فروم` | `cupy.cuda.memory.MemoryPointer.copy_from` | دالة |
| `كوبي_كودا_ميموري_ميموري_بوينتير_انسخ_فروم_اسينك` | `cupy.cuda.memory.MemoryPointer.copy_from_async` | دالة |
| `كوبي_كودا_ميموري_ميموري_بوينتير_انسخ_فروم_ديفيك` | `cupy.cuda.memory.MemoryPointer.copy_from_device` | دالة |
| `كوبي_كودا_ميموري_ميموري_بوينتير_انسخ_فروم_ديفيك_اسينك` | `cupy.cuda.memory.MemoryPointer.copy_from_device_async` | دالة |
| `كوبي_كودا_ميموري_ميموري_بوينتير_انسخ_فروم_هوست` | `cupy.cuda.memory.MemoryPointer.copy_from_host` | دالة |
| `كوبي_كودا_ميموري_ميموري_بوينتير_انسخ_فروم_هوست_اسينك` | `cupy.cuda.memory.MemoryPointer.copy_from_host_async` | دالة |
| `كوبي_كودا_ميموري_ميموري_بوينتير_ميمسيت` | `cupy.cuda.memory.MemoryPointer.memset` | دالة |
| `كوبي_كودا_ميموري_ميموري_بوينتير_ميمسيت_اسينك` | `cupy.cuda.memory.MemoryPointer.memset_async` | دالة |
| `كوبي_كودا_ميموري_هوك_جلب_ميموري_هوكس` | `cupy.cuda.memory_hook.get_memory_hooks` | دالة |
| `كوبي_كودا_ميموري_هوك_ميموري_هوك` | `cupy.cuda.memory_hook.MemoryHook` | دالة |
| `كوبي_كودا_ميموري_هوك_ميموري_هوك_الوك_بريبروسيس` | `cupy.cuda.memory_hook.MemoryHook.alloc_preprocess` | دالة |
| `كوبي_كودا_ميموري_هوك_ميموري_هوك_الوك_بوستبروسيس` | `cupy.cuda.memory_hook.MemoryHook.alloc_postprocess` | دالة |
| `كوبي_كودا_ميموري_هوك_ميموري_هوك_فري_بريبروسيس` | `cupy.cuda.memory_hook.MemoryHook.free_preprocess` | دالة |
| `كوبي_كودا_ميموري_هوك_ميموري_هوك_فري_بوستبروسيس` | `cupy.cuda.memory_hook.MemoryHook.free_postprocess` | دالة |
| `كوبي_كودا_ميموري_هوك_ميموري_هوك_مالوك_بريبروسيس` | `cupy.cuda.memory_hook.MemoryHook.malloc_preprocess` | دالة |
| `كوبي_كودا_ميموري_هوك_ميموري_هوك_مالوك_بوستبروسيس` | `cupy.cuda.memory_hook.MemoryHook.malloc_postprocess` | دالة |
| `كوبي_كودا_ميموري_هوكس_ديبوج_برينت_ديبوج_برينت_هوك` | `cupy.cuda.memory_hooks.debug_print.DebugPrintHook` | دالة |
| `كوبي_كودا_ميموري_هوكس_ديبوج_برينت_ديبوج_برينت_هوك_الوك_بوستبروسيس` | `cupy.cuda.memory_hooks.debug_print.DebugPrintHook.alloc_postprocess` | دالة |
| `كوبي_كودا_ميموري_هوكس_ديبوج_برينت_ديبوج_برينت_هوك_فري_بوستبروسيس` | `cupy.cuda.memory_hooks.debug_print.DebugPrintHook.free_postprocess` | دالة |
| `كوبي_كودا_ميموري_هوكس_ديبوج_برينت_ديبوج_برينت_هوك_مالوك_بوستبروسيس` | `cupy.cuda.memory_hooks.debug_print.DebugPrintHook.malloc_postprocess` | دالة |
| `كوبي_كودا_ميموري_هوكس_سطر_بروفيل_ستاك_فرام` | `cupy.cuda.memory_hooks.line_profile.StackFrame` | دالة |
| `كوبي_كودا_ميموري_هوكس_سطر_بروفيل_سطر_بروفيل_هوك` | `cupy.cuda.memory_hooks.line_profile.LineProfileHook` | دالة |
| `كوبي_كودا_ميموري_هوكس_سطر_بروفيل_سطر_بروفيل_هوك_الوك_بريبروسيس` | `cupy.cuda.memory_hooks.line_profile.LineProfileHook.alloc_preprocess` | دالة |
| `كوبي_كودا_ميموري_هوكس_سطر_بروفيل_سطر_بروفيل_هوك_برينت_ريبورت` | `cupy.cuda.memory_hooks.line_profile.LineProfileHook.print_report` | دالة |
| `كوبي_كودا_ميموري_هوكس_سطر_بروفيل_سطر_بروفيل_هوك_مالوك_بريبروسيس` | `cupy.cuda.memory_hooks.line_profile.LineProfileHook.malloc_preprocess` | دالة |
| `كوبي_كودا_ميموري_هوكس_سطر_بروفيل_ميموري_فرام` | `cupy.cuda.memory_hooks.line_profile.MemoryFrame` | دالة |
| `كوبي_كودا_ميموري_هوكس_سطر_بروفيل_ميموري_فرام_هومانيزيد_بايتات` | `cupy.cuda.memory_hooks.line_profile.MemoryFrame.humanized_bytes` | دالة |
| `كوبي_كودا_ميموري_ونونيد_ميموري` | `cupy.cuda.memory.UnownedMemory` | دالة |
| `كوبي_كودا_هل_افيلابل` | `cupy.cuda.is_available` | دالة |
| `كوبي_كودا_وسينج_الوكاتور` | `cupy.cuda.using_allocator` | دالة |
| `كوبي_كومون_نوع` | `cupy.common_type` | دالة |
| `كوبي_ليب_ستريد_تريكس_اس_ستريديد` | `cupy.lib.stride_tricks.as_strided` | دالة |
| `كوبي_ليب_ستريد_تريكس_منزلق_نافذة_عرض` | `cupy.lib.stride_tricks.sliding_window_view` | دالة |
| `كوبي_نتيجة_نوع` | `cupy.result_type` | دالة |
| `كوبي_نداري` | `cupy.ndarray` | دالة |
| `كوبي_نداري_عرض` | `cupy.ndarray.view` | دالة |
| `كوبي_نديم` | `cupy.ndim` | دالة |
| `كوبي_هل_افيلابل` | `cupy.is_available` | دالة |
| `كوبي_وبج_2_سكتيب` | `cupy.obj2sctype` | دالة |
| `كوبي_يسكالار` | `cupy.isscalar` | دالة |
| `كوبي_يسكتيب` | `cupy.issctype` | دالة |
| `كوبي_يسوبسكتيب` | `cupy.issubsctype` | دالة |
| `كوبي_يسوبكلاس` | `cupy.issubclass_` | دالة |
| `كوبي_NAN` | `cupy.NAN` | ثابت |
| `كوبي_NINF` | `cupy.NINF` | ثابت |
| `كوبي_NZERO` | `cupy.NZERO` | ثابت |
| `كوبي_PINF` | `cupy.PINF` | ثابت |
| `كوبي_PZERO` | `cupy.PZERO` | ثابت |
| `كوبي_كودا_رونتيم_CUDA_C_16F` | `cupy.cuda.runtime.CUDA_C_16F` | ثابت |
| `كوبي_كودا_رونتيم_CUDA_C_32F` | `cupy.cuda.runtime.CUDA_C_32F` | ثابت |
| `كوبي_كودا_رونتيم_CUDA_C_64F` | `cupy.cuda.runtime.CUDA_C_64F` | ثابت |
| `كوبي_كودا_رونتيم_CUDA_C_8I` | `cupy.cuda.runtime.CUDA_C_8I` | ثابت |
| `كوبي_كودا_رونتيم_CUDA_C_8U` | `cupy.cuda.runtime.CUDA_C_8U` | ثابت |
| `كوبي_كودا_رونتيم_CUDA_R_16BF` | `cupy.cuda.runtime.CUDA_R_16BF` | ثابت |
| `كوبي_كودا_رونتيم_CUDA_R_16F` | `cupy.cuda.runtime.CUDA_R_16F` | ثابت |
| `كوبي_كودا_رونتيم_CUDA_R_32F` | `cupy.cuda.runtime.CUDA_R_32F` | ثابت |
| `كوبي_كودا_رونتيم_CUDA_R_64F` | `cupy.cuda.runtime.CUDA_R_64F` | ثابت |
| `كوبي_كودا_رونتيم_CUDA_R_8I` | `cupy.cuda.runtime.CUDA_R_8I` | ثابت |
| `كوبي_كودا_رونتيم_CUDA_R_8U` | `cupy.cuda.runtime.CUDA_R_8U` | ثابت |
| `كوبي_كودا_كوب_CUPY_CUB_MAX` | `cupy.cuda.cub.CUPY_CUB_MAX` | ثابت |
| `كوبي_كودا_كوب_CUPY_CUB_MIN` | `cupy.cuda.cub.CUPY_CUB_MIN` | ثابت |
| `كوبي_كودا_كوب_CUPY_CUB_PROD` | `cupy.cuda.cub.CUPY_CUB_PROD` | ثابت |
| `كوبي_كودا_كوب_CUPY_CUB_SUM` | `cupy.cuda.cub.CUPY_CUB_SUM` | ثابت |
| `كوبي_كودا_كوب_CUPY_CUB_ارجماكس` | `cupy.cuda.cub.CUPY_CUB_ARGMAX` | ثابت |
| `كوبي_كودا_كوب_CUPY_CUB_ارجمين` | `cupy.cuda.cub.CUPY_CUB_ARGMIN` | ثابت |
| `كوبي_كودا_كوب_CUPY_CUB_كومبرود` | `cupy.cuda.cub.CUPY_CUB_CUMPROD` | ثابت |
| `كوبي_كودا_كوب_CUPY_CUB_كومسوم` | `cupy.cuda.cub.CUPY_CUB_CUMSUM` | ثابت |
| `كوبي_كودا_كوب_كوبي_كوب_وب_CUPY_CUB_MAX` | `cupy.cuda.cub.cupy_cub_op.CUPY_CUB_MAX` | ثابت |
| `كوبي_كودا_كوب_كوبي_كوب_وب_CUPY_CUB_MIN` | `cupy.cuda.cub.cupy_cub_op.CUPY_CUB_MIN` | ثابت |
| `كوبي_كودا_كوب_كوبي_كوب_وب_CUPY_CUB_PROD` | `cupy.cuda.cub.cupy_cub_op.CUPY_CUB_PROD` | ثابت |
| `كوبي_كودا_كوب_كوبي_كوب_وب_CUPY_CUB_SUM` | `cupy.cuda.cub.cupy_cub_op.CUPY_CUB_SUM` | ثابت |
| `كوبي_كودا_كوب_كوبي_كوب_وب_CUPY_CUB_ارجماكس` | `cupy.cuda.cub.cupy_cub_op.CUPY_CUB_ARGMAX` | ثابت |
| `كوبي_كودا_كوب_كوبي_كوب_وب_CUPY_CUB_ارجمين` | `cupy.cuda.cub.cupy_cub_op.CUPY_CUB_ARGMIN` | ثابت |
| `كوبي_كودا_كوب_كوبي_كوب_وب_CUPY_CUB_كومبرود` | `cupy.cuda.cub.cupy_cub_op.CUPY_CUB_CUMPROD` | ثابت |
| `كوبي_كودا_كوب_كوبي_كوب_وب_CUPY_CUB_كومسوم` | `cupy.cuda.cub.cupy_cub_op.CUPY_CUB_CUMSUM` | ثابت |
| `كوبي_كودا_نكل_NCCL_AVG` | `cupy.cuda.nccl.NCCL_AVG` | ثابت |
| `كوبي_كودا_نكل_NCCL_CHAR` | `cupy.cuda.nccl.NCCL_CHAR` | ثابت |
| `كوبي_كودا_نكل_NCCL_FLOAT` | `cupy.cuda.nccl.NCCL_FLOAT` | ثابت |
| `كوبي_كودا_نكل_NCCL_HALF` | `cupy.cuda.nccl.NCCL_HALF` | ثابت |
| `كوبي_كودا_نكل_NCCL_INT` | `cupy.cuda.nccl.NCCL_INT` | ثابت |
| `كوبي_كودا_نكل_NCCL_INT32` | `cupy.cuda.nccl.NCCL_INT32` | ثابت |
| `كوبي_كودا_نكل_NCCL_INT64` | `cupy.cuda.nccl.NCCL_INT64` | ثابت |
| `كوبي_كودا_نكل_NCCL_INT8` | `cupy.cuda.nccl.NCCL_INT8` | ثابت |
| `كوبي_كودا_نكل_NCCL_MAX` | `cupy.cuda.nccl.NCCL_MAX` | ثابت |
| `كوبي_كودا_نكل_NCCL_MIN` | `cupy.cuda.nccl.NCCL_MIN` | ثابت |
| `كوبي_كودا_نكل_NCCL_PROD` | `cupy.cuda.nccl.NCCL_PROD` | ثابت |
| `كوبي_كودا_نكل_NCCL_SUM` | `cupy.cuda.nccl.NCCL_SUM` | ثابت |
| `كوبي_كودا_نكل_NCCL_UINT8` | `cupy.cuda.nccl.NCCL_UINT8` | ثابت |
| `كوبي_كودا_نكل_NCCL_بفلوت16` | `cupy.cuda.nccl.NCCL_BFLOAT16` | ثابت |
| `كوبي_كودا_نكل_NCCL_داوبل` | `cupy.cuda.nccl.NCCL_DOUBLE` | ثابت |
| `كوبي_كودا_نكل_NCCL_فلوت16` | `cupy.cuda.nccl.NCCL_FLOAT16` | ثابت |
| `كوبي_كودا_نكل_NCCL_فلوت32` | `cupy.cuda.nccl.NCCL_FLOAT32` | ثابت |
| `كوبي_كودا_نكل_NCCL_فلوت64` | `cupy.cuda.nccl.NCCL_FLOAT64` | ثابت |
| `كوبي_كودا_نكل_NCCL_وينت32` | `cupy.cuda.nccl.NCCL_UINT32` | ثابت |
| `كوبي_كودا_نكل_NCCL_وينت64` | `cupy.cuda.nccl.NCCL_UINT64` | ثابت |
