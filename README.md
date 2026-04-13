# Django REST Framework — Serializers: 

> **Darajasi:** O'rta → Ilg'or  
> **Maqsad:** DRF serializerlarini ichki mexanizmi bilan birga chuqur tushunish  
> **Qamrovi:** Serializer hayot sikli, barcha metodlar, real loyiha misollari, xato holatlari

---

## Mundarija

1. [Serializer nima va nima uchun kerak?](#1-serializer-nima)
2. [Asosiy tushunchalar: instance, data, validated_data](#2-asosiy-tushunchalar)
3. [Serializer turlari](#3-serializer-turlari)
4. [To'liq hayot sikli (Lifecycle)](#4-toiq-hayot-sikli)
5. [Barcha metodlar — chuqur tahlil](#5-barcha-metodlar)
6. [Field turlari va SerializerMethodField](#6-field-turlari)
7. [Nested Serializers](#7-nested-serializers)
8. [Context ishlatish](#8-context-ishlatish)
9. [Xatolarni boshqarish](#9-xatolarni-boshqarish)
10. [Real loyiha misoli](#10-real-loyiha-misoli)
11. [Tez-tez uchraydigan xatolar va yechimlar](#11-tez-tez-uchraydigan-xatolar)
12. [Xulosa va cheat-sheet](#12-xulosa-va-cheat-sheet)

---

## 1. Serializer nima?

Serializer — bu **ikki yo'nalishli ma'lumot konverteri**.

```
Kirish (Deserializatsiya):   JSON → Python dict → Model instance
Chiqish (Serializatsiya):    Model instance → Python dict → JSON
```

### Nima uchun kerak?

Django modeli Python ob'ektlari bilan ishlaydi, lekin HTTP orqali ma'lumot **faqat JSON/XML** ko'rinishida uzatiladi. Serializer shu ikki dunyo o'rtasida ko'prik vazifasini bajaradi va qo'shimcha ravishda:

- **Validatsiya** — kiritilgan ma'lumotlar to'g'riligini tekshiradi
- **Transformatsiya** — ma'lumotni istagancha formatlash imkonini beradi
- **Xavfsizlik** — faqat ruxsat etilgan maydonlar o'tadi

---

## 2. Asosiy tushunchalar

### 2.1 `instance` — Ma'lumotlar bazasidan kelgan ob'ekt

`instance` bu — **ma'lumotlar bazasidan olingan Django model ob'ekti**.

```python
# ViewSet ichida instance qanday olinadi:
instance = self.get_object()          # GET, PUT, PATCH, DELETE
instance = MyModel.objects.get(pk=1)  # To'g'ridan-to'g'ri
```

```python
# Serializerga uzatish:
serializer = ProductSerializer(instance)          # Faqat o'qish (GET)
serializer = ProductSerializer(instance, data=request.data)  # Yangilash (PUT/PATCH)
```

| So'rov turi | `instance` mavjudmi? | Sabab                          |
|-------------|----------------------|--------------------------------|
| `GET`       | ✅ Ha                | Mavjud yozuvni qaytarish        |
| `POST`      | ❌ Yo'q              | Yangi yozuv yaratiladi          |
| `PUT`       | ✅ Ha                | Mavjud yozuvni to'liq yangilash |
| `PATCH`     | ✅ Ha                | Qisman yangilash                |
| `DELETE`    | ✅ Ha (serializersiz) | O'chirish uchun topiladi        |

---

### 2.2 `data` — Frontenddan kelgan xom ma'lumot

`data` — bu **foydalanuvchi yuborgan JSON ma'lumoti** (`request.data`).

```python
# Misol: frontend yuborgan ma'lumot
{
    "name": "iPhone 15",
    "price": 1299.99,
    "stock": 50
}
```

```python
# Serializerga uzatish:
serializer = ProductSerializer(data=request.data)
```

> ⚠️ `data` berilganda majburiy ravishda `is_valid()` chaqirilishi kerak. Aks holda `validated_data` mavjud bo'lmaydi va xato yuzaga keladi.

---

### 2.3 `validated_data` — Tozalangan ma'lumot

`validated_data` — bu **barcha validatsiyalardan muvaffaqiyatli o'tgan ma'lumot**.

```python
serializer = ProductSerializer(data=request.data)

if serializer.is_valid():
    print(serializer.validated_data)
    # {'name': 'iPhone 15', 'price': Decimal('1299.99'), 'stock': 50}
    # Eslatma: JSON string emas, Python ob'ektlari!
    
    serializer.save()  # create() yoki update() chaqiriladi
```

**`request.data` vs `validated_data` farqi:**

| Xususiyat     | `request.data`             | `validated_data`              |
|---------------|----------------------------|-------------------------------|
| Turi          | `QueryDict` / `dict` (xom) | `OrderedDict` (tozalangan)    |
| Python tipi   | Faqat string               | To'g'ri Python tipi (int, Decimal...) |
| Holati        | Validatsiyasiz             | Validatsiyadan o'tgan          |
| Mavjudligi    | Har doim                   | Faqat `is_valid()` dan keyin  |

---

## 3. Serializer turlari

### 3.1 `serializers.Serializer` — Qo'lda boshqariladigan

Hamma narsa qo'lda yoziladi. `create()` va `update()` metodlarini o'zingiz implement qilasiz.

```python
from rest_framework import serializers
from .models import Product

class ProductSerializer(serializers.Serializer):
    id    = serializers.IntegerField(read_only=True)
    name  = serializers.CharField(max_length=200)
    price = serializers.DecimalField(max_digits=10, decimal_places=2)
    stock = serializers.IntegerField(default=0)

    def create(self, validated_data):
        return Product.objects.create(**validated_data)

    def update(self, instance, validated_data):
        instance.name  = validated_data.get('name', instance.name)
        instance.price = validated_data.get('price', instance.price)
        instance.stock = validated_data.get('stock', instance.stock)
        instance.save()
        return instance
```

**Qachon ishlatiladi:**
- Model bilan bog'liq bo'lmagan ma'lumotlar (hisob-kitoblar, tashqi API ma'lumotlari)
- Murakkab transformatsiyalar talab qilinganda
- Bir nechta modeldan ma'lumot yig'ish kerak bo'lganda

---

### 3.2 `serializers.ModelSerializer` — Modelga bog'langan (Ko'p ishlatiladi)

Meta klassida model va maydonlar ko'rsatiladi. `create()` va `update()` avtomatik ishlaydi.

```python
class ProductSerializer(serializers.ModelSerializer):
    class Meta:
        model  = Product
        fields = ['id', 'name', 'price', 'stock', 'created_at']
        # yoki: fields = '__all__'  # Barcha maydonlar
        read_only_fields = ['id', 'created_at']
        extra_kwargs = {
            'price': {'min_value': 0},
            'stock': {'min_value': 0, 'default': 0}
        }
```

**`fields` ni to'g'ri sozlash:**

```python
# 1. Aniq ro'yxat (tavsiya etiladi — xavfsiz)
fields = ['id', 'name', 'price']

# 2. Barcha maydonlar (ehtiyot bo'ling — maxfiy ma'lumotlar chiqib ketishi mumkin)
fields = '__all__'

# 3. Ba'zilarini chiqarib tashlash
exclude = ['password', 'internal_notes']
```

---

## 4. To'liq hayot sikli

### POST so'rovi (Yaratish)

```
request.data (xom JSON)
    │
    ▼
to_internal_value(data)      ← JSON → Python dict (field bo'yicha parsing)
    │
    ▼
validate_<field>(value)       ← Har bir maydon alohida tekshiriladi
    │
    ▼
validate(attrs)               ← Barcha maydonlar birgalikda tekshiriladi
    │
    ▼
validated_data                ← Tozalangan ma'lumot tayyor
    │
    ▼
create(validated_data)        ← DB ga yoziladi
    │
    ▼
to_representation(instance)   ← Yangi ob'ekt JSON ga aylantiriladi
    │
    ▼
Response (JSON)
```

---

### PUT / PATCH so'rovi (Yangilash)

```
instance (DB dan) + request.data (frontenddan)
    │
    ▼
to_internal_value(data)
    │
    ▼
validate_<field>(value)
    │
    ▼
validate(attrs)
    │
    ▼
update(instance, validated_data)   ← Mavjud ob'ekt yangilanadi
    │
    ▼
to_representation(instance)
    │
    ▼
Response (JSON)
```

> **PUT vs PATCH farqi:**  
> `PUT` — barcha maydonlar talab qilinadi (to'liq yangilash)  
> `PATCH` — faqat o'zgartirilayotgan maydonlar yuboriladi (`partial=True` bilan)

```python
# PATCH uchun serializer:
serializer = ProductSerializer(instance, data=request.data, partial=True)
```

---

### GET so'rovi (O'qish)

```
instance (DB dan)
    │
    ▼
to_representation(instance)   ← Ob'ekt JSON ga aylantiriladi
    │
    ▼
Response (JSON)
```

---

## 5. Barcha metodlar — chuqur tahlil

### 5.1 `to_internal_value(self, data)`

**Vazifasi:** Xom JSON ma'lumotini Python tipiga o'giradi (validatsiyadan *oldin*).

```python
def to_internal_value(self, data):
    # Agar kerak bo'lsa, ma'lumotni oldindan qayta ishlash
    if isinstance(data.get('price'), str):
        data['price'] = data['price'].replace(',', '.')
    
    return super().to_internal_value(data)
```

**Qachon override qilinadi:**
- Kiritilgan ma'lumotni formatlash (masalan, vergulni nuqtaga almashtirish)
- Tashqi API formatidan ichki formatga o'tkazish
- Maydon nomlarini o'zgartirish

---

### 5.2 `validate_<fieldname>(self, value)`

**Vazifasi:** Bitta maydonni alohida tekshiradi.

```python
def validate_price(self, value):
    if value <= 0:
        raise serializers.ValidationError("Narx musbat bo'lishi kerak.")
    if value > 1_000_000:
        raise serializers.ValidationError("Narx 1,000,000 dan oshmasligi kerak.")
    return round(value, 2)  # Yaxlitlangan holda qaytariladi

def validate_name(self, value):
    if Product.objects.filter(name__iexact=value).exists():
        raise serializers.ValidationError("Bu nom allaqachon mavjud.")
    return value.strip().title()  # Tozalab, Title Case da qaytarish
```

> ✅ Qaytarilgan `value` keyingi bosqichlarga uzatiladi — uni o'zgartirish mumkin!

---

### 5.3 `validate(self, attrs)`

**Vazifasi:** Barcha maydonlarni *birgalikda* tekshiradi (cross-field validatsiya).

```python
def validate(self, attrs):
    # Chegirma narxi asosiy narxdan katta bo'lmasin
    if attrs.get('discount_price') and attrs.get('price'):
        if attrs['discount_price'] >= attrs['price']:
            raise serializers.ValidationError({
                'discount_price': "Chegirma narxi asosiy narxdan kichik bo'lishi kerak."
            })
    
    # Boshlanish sanasi tugash sanasidan oldin bo'lishi kerak
    if attrs.get('start_date') and attrs.get('end_date'):
        if attrs['start_date'] >= attrs['end_date']:
            raise serializers.ValidationError(
                "Boshlanish sanasi tugash sanasidan oldin bo'lishi kerak."
            )
    
    return attrs
```

**`validate_<field>` vs `validate` qaysi biri qachon?**

| Vaziyat                          | Metod               |
|----------------------------------|---------------------|
| Bitta maydon tekshiruvi           | `validate_<field>`  |
| Ikki yoki undan ko'p maydon      | `validate`          |
| Boshqa modelga bog'liq tekshiruv | `validate`          |

---

### 5.4 `create(self, validated_data)`

**Vazifasi:** `POST` so'rovida yangi ob'ekt yaratadi.

```python
# Oddiy holat — ModelSerializer avtomatik qiladi:
def create(self, validated_data):
    return Product.objects.create(**validated_data)

# Murakkabroq holat — ManyToMany bilan:
def create(self, validated_data):
    tags = validated_data.pop('tags', [])      # M2M maydonni ajratib olish
    instance = Product.objects.create(**validated_data)
    instance.tags.set(tags)                     # M2M o'rnatish
    return instance

# Nested ob'ekt yaratish bilan:
def create(self, validated_data):
    images_data = validated_data.pop('images', [])
    product = Product.objects.create(**validated_data)
    for image_data in images_data:
        ProductImage.objects.create(product=product, **image_data)
    return product
```

---

### 5.5 `update(self, instance, validated_data)`

**Vazifasi:** `PUT` yoki `PATCH` so'rovida mavjud ob'ektni yangilaydi.

```python
def update(self, instance, validated_data):
    # Oddiy maydonlarni yangilash
    instance.name  = validated_data.get('name', instance.name)
    instance.price = validated_data.get('price', instance.price)
    instance.stock = validated_data.get('stock', instance.stock)

    # ManyToMany maydonlarni yangilash
    if 'tags' in validated_data:
        instance.tags.set(validated_data.pop('tags'))

    instance.save()
    return instance
```

> **`get()` va `pop()` farqi:**
> - `validated_data.get('name', instance.name)` — mavjud bo'lmasa eski qiymatni qoldiradi (PATCH uchun muhim)
> - `validated_data.pop('tags')` — kalitni o'chirib, qiymatni oladi (M2M uchun)

---

### 5.6 `to_representation(self, instance)`

**Vazifasi:** Python ob'ektini JSON ga aylantiradi (chiqish formati).

```python
def to_representation(self, instance):
    data = super().to_representation(instance)
    
    # Narxni valyuta bilan formatlash
    data['price'] = f"${instance.price:,.2f}"
    
    # Foydalanuvchiga ko'ra ba'zi maydonlarni yashirish
    request = self.context.get('request')
    if request and not request.user.is_staff:
        data.pop('internal_notes', None)
        data.pop('cost_price', None)
    
    # Qo'shimcha hisoblangan maydon qo'shish
    data['discount_percentage'] = instance.get_discount_percentage()
    
    return data
```

**Faqat chiqishda (read-only) maydon qo'shish:**

```python
class ProductSerializer(serializers.ModelSerializer):
    class Meta:
        model  = Product
        fields = ['id', 'name', 'price', 'is_expensive']
    
    def to_representation(self, instance):
        data = super().to_representation(instance)
        data['is_expensive'] = instance.price > 1000
        return data
```

---

### 5.7 `is_valid(self, raise_exception=False)`

**Vazifasi:** Validatsiya jarayonini ishga tushiradi.

```python
serializer = ProductSerializer(data=request.data)

# 1-usul: Qo'lda xatoni tekshirish
if serializer.is_valid():
    serializer.save()
else:
    return Response(serializer.errors, status=400)

# 2-usul: Avtomatik exception (tavsiya etiladi)
serializer.is_valid(raise_exception=True)
# Agar xato bo'lsa, 400 Bad Request avtomatik qaytariladi
serializer.save()
```

---

### 5.8 `save(self, **kwargs)`

**Vazifasi:** `create()` yoki `update()` metodini chaqiradi.

```python
# Ichki mexanizmi (taxminan):
def save(self, **kwargs):
    validated_data = {**self.validated_data, **kwargs}
    
    if self.instance is not None:
        self.instance = self.update(self.instance, validated_data)
    else:
        self.instance = self.create(validated_data)
    
    return self.instance
```

**`kwargs` bilan qo'shimcha ma'lumot uzatish:**

```python
# ViewSet ichida foydalanuvchini avtomatik belgilash:
serializer.save(owner=request.user)
serializer.save(created_by=request.user, updated_at=timezone.now())
```

---

## 6. Field turlari

### 6.1 Asosiy maydon turlari

```python
class ProductSerializer(serializers.ModelSerializer):
    # Matn
    name        = serializers.CharField(max_length=200, min_length=2)
    description = serializers.CharField(allow_blank=True, required=False)
    
    # Raqam
    price       = serializers.DecimalField(max_digits=10, decimal_places=2, min_value=0)
    stock       = serializers.IntegerField(min_value=0, default=0)
    rating      = serializers.FloatField(min_value=0, max_value=5)
    
    # Mantiqiy
    is_active   = serializers.BooleanField(default=True)
    
    # Sana va vaqt
    created_at  = serializers.DateTimeField(read_only=True)
    sale_date   = serializers.DateField(required=False)
    
    # Ro'yxat va ob'ekt
    tags        = serializers.ListField(child=serializers.CharField())
    metadata    = serializers.DictField(child=serializers.IntegerField())
```

---

### 6.2 `SerializerMethodField` — Hisoblangan maydon

Read-only, `get_<fieldname>` metodi bilan ishlaydi.

```python
class ProductSerializer(serializers.ModelSerializer):
    full_info       = serializers.SerializerMethodField()
    discount_price  = serializers.SerializerMethodField()
    current_user_id = serializers.SerializerMethodField()

    class Meta:
        model  = Product
        fields = ['id', 'name', 'price', 'full_info', 'discount_price', 'current_user_id']

    def get_full_info(self, obj):
        # obj — bu model instance
        return f"{obj.name} | Narx: ${obj.price} | Qoldiq: {obj.stock} dona"

    def get_discount_price(self, obj):
        if obj.discount_percentage:
            return round(obj.price * (1 - obj.discount_percentage / 100), 2)
        return None

    def get_current_user_id(self, obj):
        # Context orqali request ga kirish
        request = self.context.get('request')
        if request and request.user.is_authenticated:
            return request.user.id
        return None
```

---

### 6.3 `source` parametri — Maydon nomini o'zgartirish

```python
class ProductSerializer(serializers.ModelSerializer):
    # Model maydoni: product_name → API maydoni: name
    name         = serializers.CharField(source='product_name')
    
    # Bog'liq model maydoni
    category     = serializers.CharField(source='category.name')
    
    # Metod natijasi
    upper_name   = serializers.CharField(source='get_upper_name')
```

---

## 7. Nested Serializers

### 7.1 Read-only nested

```python
class CategorySerializer(serializers.ModelSerializer):
    class Meta:
        model  = Category
        fields = ['id', 'name']

class ProductSerializer(serializers.ModelSerializer):
    category = CategorySerializer(read_only=True)     # Faqat o'qish
    
    class Meta:
        model  = Product
        fields = ['id', 'name', 'price', 'category']
```

### 7.2 Yozish uchun nested (murakkab)

```python
class ProductSerializer(serializers.ModelSerializer):
    images = ProductImageSerializer(many=True)
    
    class Meta:
        model  = Product
        fields = ['id', 'name', 'price', 'images']
    
    def create(self, validated_data):
        images_data = validated_data.pop('images')
        product = Product.objects.create(**validated_data)
        for image_data in images_data:
            ProductImage.objects.create(product=product, **image_data)
        return product
    
    def update(self, instance, validated_data):
        images_data = validated_data.pop('images', None)
        instance = super().update(instance, validated_data)
        
        if images_data is not None:
            instance.images.all().delete()  # Eskilarini o'chirish
            for image_data in images_data:
                ProductImage.objects.create(product=instance, **image_data)
        
        return instance
```

---

## 8. Context ishlatish

Context — serializer ichida request, view yoki boshqa ma'lumotlarga kirish imkonini beradi.

```python
# ViewSet da context avtomatik uzatiladi
class ProductViewSet(viewsets.ModelViewSet):
    serializer_class = ProductSerializer

# Qo'lda uzatish:
serializer = ProductSerializer(
    instance,
    context={'request': request, 'extra_data': some_value}
)
```

```python
# Serializer ichida context ishlatish:
class ProductSerializer(serializers.ModelSerializer):
    def to_representation(self, instance):
        data = super().to_representation(instance)
        request = self.context.get('request')
        
        # Faqat admin uchun qo'shimcha maydon
        if request and request.user.is_staff:
            data['cost_price'] = str(instance.cost_price)
        
        return data
    
    def validate_stock(self, value):
        request = self.context.get('request')
        # Faqat warehouse manager zaxirani kamaytirishga ruxsatli
        if value < 0 and not request.user.has_perm('warehouse.reduce_stock'):
            raise serializers.ValidationError("Ruxsatingiz yo'q.")
        return value
```

---

## 9. Xatolarni boshqarish

### 9.1 Xato turlari va formati

```python
# Maydon darajasidagi xato
{
    "name": ["Bu maydon bo'sh bo'lishi mumkin emas."],
    "price": ["Musbat raqam kiritilishi kerak."]
}

# Maydonlarararo xato (validate metodidan)
{
    "non_field_errors": ["Boshlanish sanasi tugash sanasidan keyin bo'lishi mumkin emas."]
}

# Aniq maydonli maydonlarararo xato
{
    "discount_price": ["Chegirma narxi asosiy narxdan kichik bo'lishi kerak."]
}
```

### 9.2 Custom exception handler

```python
# settings.py
REST_FRAMEWORK = {
    'EXCEPTION_HANDLER': 'myapp.exceptions.custom_exception_handler'
}

# myapp/exceptions.py
from rest_framework.views import exception_handler

def custom_exception_handler(exc, context):
    response = exception_handler(exc, context)
    
    if response is not None:
        response.data = {
            'success': False,
            'errors': response.data,
            'status_code': response.status_code
        }
    
    return response
```

---

## 10. Real loyiha misoli

E-commerce mahsulot serializeri — hamma tushunchalar birgalikda:

```python
from rest_framework import serializers
from .models import Product, Category, ProductImage


class ProductImageSerializer(serializers.ModelSerializer):
    class Meta:
        model  = ProductImage
        fields = ['id', 'url', 'alt_text', 'is_primary']


class ProductListSerializer(serializers.ModelSerializer):
    """Ro'yxat ko'rinishi uchun — kam maydon, tez ishlaydi"""
    category_name = serializers.CharField(source='category.name', read_only=True)
    
    class Meta:
        model  = Product
        fields = ['id', 'name', 'price', 'category_name', 'is_active']


class ProductDetailSerializer(serializers.ModelSerializer):
    """To'liq ko'rinish uchun — barcha maydonlar"""
    images              = ProductImageSerializer(many=True, read_only=True)
    full_description    = serializers.SerializerMethodField()
    is_in_stock         = serializers.SerializerMethodField()
    
    class Meta:
        model  = Product
        fields = [
            'id', 'name', 'description', 'price', 'stock',
            'category', 'images', 'full_description',
            'is_in_stock', 'created_at', 'updated_at'
        ]
        read_only_fields = ['id', 'created_at', 'updated_at']
        extra_kwargs = {
            'price': {'min_value': 0},
            'stock': {'min_value': 0}
        }

    # --- Hisoblangan maydonlar ---

    def get_full_description(self, obj):
        return f"{obj.name}: {obj.description or 'Tavsif mavjud emas'}"

    def get_is_in_stock(self, obj):
        return obj.stock > 0

    # --- Validatsiya ---

    def validate_name(self, value):
        value = value.strip()
        if len(value) < 3:
            raise serializers.ValidationError("Nom kamida 3 harfdan iborat bo'lishi kerak.")
        # Tahrirlash holatida o'zini hisobga olmaslik
        qs = Product.objects.filter(name__iexact=value)
        if self.instance:
            qs = qs.exclude(pk=self.instance.pk)
        if qs.exists():
            raise serializers.ValidationError("Bu nomli mahsulot allaqachon mavjud.")
        return value

    def validate_price(self, value):
        if value <= 0:
            raise serializers.ValidationError("Narx musbat bo'lishi kerak.")
        return value

    def validate(self, attrs):
        # Narx mavjud bo'lsa va chegirma narxi ham bo'lsa
        price          = attrs.get('price', getattr(self.instance, 'price', None))
        discount_price = attrs.get('discount_price')
        
        if discount_price and price and discount_price >= price:
            raise serializers.ValidationError({
                'discount_price': "Chegirma narxi asosiy narxdan kam bo'lishi kerak."
            })
        return attrs

    # --- Yaratish va yangilash ---

    def create(self, validated_data):
        # Agar images alohida boshqarilsa:
        # images_data = validated_data.pop('images', [])
        product = Product.objects.create(**validated_data)
        # ProductImage.objects.bulk_create([...])
        return product

    def update(self, instance, validated_data):
        for attr, value in validated_data.items():
            setattr(instance, attr, value)
        instance.save()
        return instance

    # --- Chiqish formati ---

    def to_representation(self, instance):
        data    = super().to_representation(instance)
        request = self.context.get('request')
        
        # Faqat autentifikatsiyalangan foydalanuvchi uchun maxfiy maydonlar
        if not (request and request.user.is_staff):
            data.pop('cost_price', None)
        
        # Narxni formatlash
        data['price_formatted'] = f"${instance.price:,.2f}"
        
        return data
```

---

## 11. Tez-tez uchraydigan xatolar va yechimlar

### ❌ `is_valid()` chaqirmasdan `validated_data` ga murojaat

```python
# Xato
serializer = ProductSerializer(data=request.data)
serializer.save()  # AssertionError!

# To'g'ri
serializer = ProductSerializer(data=request.data)
serializer.is_valid(raise_exception=True)
serializer.save()
```

---

### ❌ `create()` da ManyToMany to'g'ri ishlamaslik

```python
# Xato — M2M ni **validated_data ga o'tkazib bo'lmaydi
def create(self, validated_data):
    return Product.objects.create(**validated_data)  # ❌

# To'g'ri — M2M ni oldin ajratib olish
def create(self, validated_data):
    tags = validated_data.pop('tags', [])
    instance = Product.objects.create(**validated_data)
    instance.tags.set(tags)
    return instance
```

---

### ❌ `PATCH` da `instance` bermaslik

```python
# Xato — instance berilmasa PATCH POST kabi ishlaydi
serializer = ProductSerializer(data=request.data, partial=True)

# To'g'ri
instance   = self.get_object()
serializer = ProductSerializer(instance, data=request.data, partial=True)
```

---

### ❌ `to_representation` da `super()` chaqirmaslik

```python
# Xato — boshqa maydonlar yo'qoladi
def to_representation(self, instance):
    return {'name': instance.name}

# To'g'ri
def to_representation(self, instance):
    data = super().to_representation(instance)  # Avval standart
    data['extra'] = 'qo\'shimcha'               # Keyin o'zgartirish
    return data
```

---

## 12. Xulosa va cheat-sheet

### Tezkor eslatma jadvali

| Metod                    | Qachon chaqiriladi     | Nima qaytaradi | Override sababi                    |
|--------------------------|------------------------|----------------|-------------------------------------|
| `to_internal_value`      | POST, PUT, PATCH       | `dict`         | Kiruvchi ma'lumotni formatlash      |
| `validate_<field>`       | POST, PUT, PATCH       | `value`        | Bitta maydonni tekshirish           |
| `validate`               | POST, PUT, PATCH       | `attrs`        | Maydonlarararo tekshiruv            |
| `create`                 | POST (`save()` orqali) | `instance`     | Murakkab yaratish (M2M, nested)     |
| `update`                 | PUT/PATCH (`save()`)   | `instance`     | Murakkab yangilash                  |
| `to_representation`      | GET (va save() keyin)  | `dict`         | Chiqish formatini moslashtirish     |
| `is_valid`               | Har doim               | `bool`         | Odatda override qilinmaydi          |
| `save`                   | Har doim               | `instance`     | Odatda override qilinmaydi          |

---

### Minimal ViewSet misoli

```python
class ProductViewSet(viewsets.ModelViewSet):
    queryset         = Product.objects.all()
    serializer_class = ProductDetailSerializer
    
    def get_serializer_class(self):
        if self.action == 'list':
            return ProductListSerializer
        return ProductDetailSerializer
    
    def perform_create(self, serializer):
        serializer.save(created_by=self.request.user)
    
    def perform_update(self, serializer):
        serializer.save(updated_by=self.request.user)
```

---

> **Eslatma:** Serializer — bu DRF ning eng kuchli va moslashuvchan qismi. Uning hayot siklini va har bir metodning aniq vazifasini tushungan dasturchi murakkab API larni ham oson va xavfsiz yoza oladi.
