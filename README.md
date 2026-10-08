import requests

try:
    res = requests.get("http://ip-api.com/json/8.8.8.8").json()
    print("Test başarılı! Ülke:", res.get("country"))
except Exception as e:
    print("Hata oluştu:", e)
import sys
import requests
import dns.resolver

def ip_sorgula(hedef):
    print(f"\n[+] '{hedef}' için IP ve Konum Bilgileri Taranıyor...")
    try:
        url = f"http://ip-api.com/json/{hedef}"
        response = requests.get(url, timeout=10)
        response.raise_for_status()
        data = response.json()
        
        if data.get("status") == "success":
            print(f" -> IP Adresi    : {data.get('query')}")
            print(f" -> Ülke         : {data.get('country')} ({data.get('countryCode')})")
            print(f" -> Şehir        : {data.get('city')}")
            print(f" -> Bölge        : {data.get('regionName')}")
            print(f" -> ISP / Servis : {data.get('isp')}")
            print(f" -> Organizasyon : {data.get('org')}")
            print(f" -> Enlem/Boylam : {data.get('lat')}, {data.get('lon')}")
        else:
            print(f" [-] Bilgi bulunamadı. Sebep: {data.get('message', 'Bilinmeyen hata')}")
    except requests.exceptions.RequestException as e:
        print(f" [-] Ağ/Bağlantı Hatası: {e}")

def dns_sorgula(domain):
    print(f"\n[+] '{domain}' için DNS Kayıtları Sorgulanıyor...")
    kayit_tipleri = ['A', 'MX', 'NS', 'TXT']
    
    for kayit in kayit_tipleri:
        try:
            cevaplar = dns.resolver.resolve(domain, kayit)
            print(f" -> {kayit} Kayıtları:")
            for rdata in cevaplar:
                print(f"    - {rdata.to_text()}")
        except (dns.resolver.NoAnswer, dns.resolver.NXDOMAIN):
            print(f" -> {kayit} Kayıtları: Bulunamadı")
        except Exception as e:
            print(f" -> {kayit} Sorgulama Hatası: {e}")

def main():
    while True:
        print("\n====================================")
        print("        GÜVENLİ OSINT ARACI         ")
        print("====================================")
        print("1- IP / Konum Sorgula")
        print("2- Domain DNS Kayıtları Sorgula")
        print("3- Çıkış")
        
        secim = input("\nSeçiminiz (1/2/3): ").strip()
        
        if secim == "1":
            hedef = input("IP veya Domain girin (örn: 8.8.8.8 veya example.com): ").strip()
            if hedef:
                ip_sorgula(hedef)
            else:
                print(" [-] Geçersiz girdi.")
        elif secim == "2":
            domain = input("Domain girin (örn: example.com): ").strip()
            if domain:
                dns_sorgula(domain)
            else:
                print(" [-] Geçersiz girdi.")
        elif secim == "3":
            print("Çıkış yapılıyor...")
            sys.exit(0)
        else:
            print(" [-] Geçersiz seçim, lütfen tekrar deneyin.")

if __name__ == "__main__":
    main()

