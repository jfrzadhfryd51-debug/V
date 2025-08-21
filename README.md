# V
هوش مصنوعی
import time
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.chrome.service import Service
from selenium.webdriver.chrome.options import Options
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
import requests
from bs4 import BeautifulSoup

class GoogleSearchBot:
    def __init__(self):
        """ربات جستجوی گوگل را راه‌اندازی می‌کند"""
        self.driver = None
        self.setup_driver()
    
    def setup_driver(self):
        """تنظیم مرورگر کروم"""
        chrome_options = Options()
        chrome_options.add_argument('--headless')  # اجرای بدون نمایش مرورگر
        chrome_options.add_argument('--no-sandbox')
        chrome_options.add_argument('--disable-dev-shm-usage')
        chrome_options.add_argument('--user-agent=Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36')
        
        try:
            # اگر ChromeDriver در PATH است
            self.driver = webdriver.Chrome(options=chrome_options)
        except Exception as e:
            print(f"خطا در راه‌اندازی مرورگر: {e}")
            print("لطفاً ChromeDriver را نصب کنید")
    
    def search_google(self, query):
        """جستجو در گوگل"""
        try:
            self.driver.get("https://www.google.com")
            
            # پیدا کردن کادر جستجو
            search_box = WebDriverWait(self.driver, 10).until(
                EC.presence_of_element_located((By.NAME, "q"))
            )
            
            # تایپ کردن کلیدواژه
            search_box.clear()
            search_box.send_keys(query)
            search_box.send_keys(Keys.RETURN)
            
            # انتظار برای بارگیری نتایج
            WebDriverWait(self.driver, 10).until(
                EC.presence_of_element_located((By.ID, "search"))
            )
            
            # استخراج نتایج
            results = self.extract_results()
            return results
            
        except Exception as e:
            print(f"خطا در جستجو: {e}")
            return []
    
    def extract_results(self):
        """استخراج نتایج جستجو"""
        results = []
        try:
            # پیدا کردن عناصر نتایج
            search_results = self.driver.find_elements(By.CSS_SELECTOR, "div.g")
            
            for result in search_results[:10]:  # ۱۰ نتیجه اول
                try:
                    # عنوان
                    title_element = result.find_element(By.CSS_SELECTOR, "h3")
                    title = title_element.text
                    
                    # لینک
                    link_element = result.find_element(By.CSS_SELECTOR, "a")
                    link = link_element.get_attribute("href")
                    
                    # توضیحات
                    try:
                        desc_element = result.find_element(By.CSS_SELECTOR, "span")
                        description = desc_element.text
                    except:
                        description = "توضیحی موجود نیست"
                    
                    results.append({
                        'title': title,
                        'link': link,
                        'description': description
                    })
                except:
                    continue
                    
        except Exception as e:
            print(f"خطا در استخراج نتایج: {e}")
        
        return results
    
    def get_page_content(self, url):
        """دریافت محتوای یک صفحه وب"""
        try:
            headers = {
                'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36'
            }
            response = requests.get(url, headers=headers, timeout=10)
            response.raise_for_status()
            
            soup = BeautifulSoup(response.content, 'html.parser')
            
            # حذف اسکریپت‌ها و استایل‌ها
            for script in soup(["script", "style"]):
                script.decompose()
            
            # استخراج متن
            text = soup.get_text()
            lines = (line.strip() for line in text.splitlines())
            chunks = (phrase.strip() for line in lines for phrase in line.split("  "))
            text = ' '.join(chunk for chunk in chunks if chunk)
            
            return text[:2000]  # ۲۰۰۰ کاراکتر اول
            
        except Exception as e:
            return f"خطا در دریافت محتوا: {e}"
    
    def intelligent_search(self, query):
        """جستجوی هوشمند با تحلیل نتایج"""
        print(f"🔍 در حال جستجو برای: {query}")
        results = self.search_google(query)
        
        if not results:
            return "متأسفانه هیچ نتیجه‌ای پیدا نشد."
        
        response = f"📊 {len(results)} نتیجه پیدا شد:\n\n"
        
        for i, result in enumerate(results[:5], 1):
            response += f"{i}. 📝 {result['title']}\n"
            response += f"🔗 {result['link']}\n"
            response += f"💬 {result['description'][:200]}...\n\n"
        
        return response
    
    def close(self):
        """بستن مرورگر"""
        if self.driver:
            self.driver.quit()

# مثال استفاده
def main():
    # ایجاد ربات
    bot = GoogleSearchBot()
    
    try:
        while True:
            print("\n" + "="*50)
            print("🤖 ربات جستجوی گوگل")
            print("="*50)
            
            query = input("سوال خود را بپرسید (یا 'exit' برای خروج): ")
            
            if query.lower() in ['exit', 'خروج', 'quit']:
                print("خداحافظ! 👋")
                break
            
            if query.strip():
                result = bot.intelligent_search(query)
                print("\n" + result)
            
    except KeyboardInterrupt:
        print("\n\nبرنامه متوقف شد.")
    finally:
        bot.close()

if __name__ == "__main__":
    # نصب پکیج‌های مورد نیاز
    print("برای اجرای این کد، ابتدا پکیج‌های زیر را نصب کنید:")
    print("pip install selenium requests beautifulsoup4")
    print("همچنین ChromeDriver را دانلود و نصب کنید.")
    print("\n")
    
    main()
    
