# AI Studio Atölyesi

Node.js ve Docker ile çalışan Türkçe AI uygulaması. Ana AI akışı sunucu tarafında Gemini API kullanır; varsayılan model `gemini-3.8-flash` olup Render ortam değişkeniyle değiştirilebilir. Çoklu AI ekranındaki OpenAI ve Anthropic bağlantıları isteğe bağlı, ayrı sağlayıcılardır.

## Gerekli Render ortam değişkenleri

- `GEMINI_API_KEY`: Google AI Studio / Gemini Developer API anahtarı. Yalnızca Render Environment bölümüne girin; repoya veya tarayıcı koduna eklemeyin.
- `APP_ACCESS_PASSWORD`: Uygulama giriş parolası.
- `APP_ADMIN_PASSWORD`: Yönetim paneli parolası; `APP_ACCESS_PASSWORD` ile aynı olmayacak şekilde belirleyin.
- `GEMINI_MODEL`: İsteğe bağlı. Varsayılan `gemini-3.8-flash`.

`.env.example` yalnızca değişken adlarını ve örnek yer tutucuları içerir. Gerçek değerleri asla commit etmeyin. Google AI Studio'daki ücretsiz kullanım kota ve proje uygunluğuna tabidir; ücretsiz katman koşulları veri kullanımını da kapsayabilir.

## Render

Bu repo Docker ile dağıtılabilir. Render'da Dockerfile yolu `./Dockerfile`, sağlık kontrol yolu `/` ve gerekli değişkenler Environment bölümünde ayarlanmalıdır. Container `PORT` ortam değişkenini kullanır (varsayılan 3000).
