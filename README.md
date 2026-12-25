# kedai-punya-piti
kedai piti dengan berbagai macam menu makanan dan minuman nyam nyam
# Kasir Sederhana UMKM "Warung Kopi Nusantara" (versi Python)

# Menu 1-5 = minuman, menu 6-10 = makanan
NAMA_MENU = [
    "Kopi Susu", "Kopi Hitam", "Teh Manis", "Es Jeruk", "Coklat Panas",
    "Roti Bakar", "Nasi Goreng", "Mie Goreng", "Pisang Goreng", "Kentang Goreng",
]
HARGA_MENU = [
    18000, 12000, 8000, 10000, 15000,
    15000, 22000, 20000, 12000, 14000,
]
JUMLAH_MENU = len(NAMA_MENU)
JUMLAH_MINUMAN = 5
BATAS_DISKON = 75000   # belanja minimal untuk diskon (Rp)
PERSEN_DISKON = 8      # besar diskon (%)


def format_rupiah(angka):
    return "Rp" + f"{angka:,}".replace(",", ".")


def tampilkan_menu():
    print("\n=== MENU ===")
    for i in range(JUMLAH_MENU):
        if i == 0:
            print("-- Minuman --")
        if i == JUMLAH_MINUMAN:
            print("-- Makanan --")
        print(f"{i + 1:>2}. {NAMA_MENU[i]:<16}{format_rupiah(HARGA_MENU[i])}")
    print(" 0. Selesai")


def baca_angka(pesan):
    """Minta input angka bulat; kalau bukan angka, ulangi."""
    while True:
        try:
            return int(input(pesan))
        except ValueError:
            print("Input harus berupa angka.")


def baca_pilihan():
    while True:
        pilihan = baca_angka("Pilih kode menu: ")
        if 0 <= pilihan <= JUMLAH_MENU:
            return pilihan
        print("Kode tidak valid, coba lagi.")


def baca_jumlah():
    while True:
        jumlah = baca_angka("Jumlah porsi: ")
        if jumlah > 0:
            return jumlah
        print("Jumlah harus bilangan bulat positif.")


def hitung_subtotal(harga, jumlah):
    return harga * jumlah


def hitung_total(keranjang):
    return sum(hitung_subtotal(item["harga"], item["jumlah"]) for item in keranjang)


def hitung_diskon(total):
    if total >= BATAS_DISKON:
        return total * PERSEN_DISKON // 100
    return 0


def tampil_baris(label, nilai):
    print(f"{label:<26}{format_rupiah(nilai):>14}")


def tampil_item(keranjang):
    for item in keranjang:
        subtotal = hitung_subtotal(item["harga"], item["jumlah"])
        print(f"{item['nama']:<16} {item['jumlah']} x "
              f"{format_rupiah(item['harga']):<8}{format_rupiah(subtotal):>10}")


def tampilkan_ringkasan(keranjang, total, diskon, total_bayar):
    print("\n" + "-" * 40)
    print("RINGKASAN PESANAN")
    print("-" * 40)
    tampil_item(keranjang)
    print("-" * 40)
    tampil_baris("Total belanja", total)
    tampil_baris(f"Diskon {PERSEN_DISKON}%", diskon)
    tampil_baris("TOTAL YANG HARUS DIBAYAR", total_bayar)
    print("-" * 40)
    if diskon == 0:
        print(f"(Belanja min. {format_rupiah(BATAS_DISKON)} "
              f"dapat diskon {PERSEN_DISKON}%)")


def baca_pembayaran(total_bayar):
    while True:
        dibayar = baca_angka("Uang dibayar: Rp")
        if dibayar >= total_bayar:
            return dibayar
        print("Uang kurang, masukkan nominal yang cukup.")


def tampilkan_struk(keranjang, total, diskon, dibayar, kembalian):
    print("\n" + "=" * 40)
    print("         WARUNG KOPI NUSANTARA")
    print("=" * 40)
    tampil_item(keranjang)
    print("-" * 40)
    tampil_baris("Total", total)
    tampil_baris("Diskon", diskon)
    tampil_baris("Total bayar", total - diskon)
    tampil_baris("Dibayar", dibayar)
    tampil_baris("Kembalian", kembalian)
    print("=" * 40)
    print("     Terima kasih sudah berbelanja!")


def main():
    keranjang = []
    while True:
        tampilkan_menu()
        pilihan = baca_pilihan()
        if pilihan == 0:
            break
        jumlah = baca_jumlah()
        keranjang.append({
            "nama": NAMA_MENU[pilihan - 1],
            "harga": HARGA_MENU[pilihan - 1],
            "jumlah": jumlah,
        })

    if not keranjang:
        print("Tidak ada transaksi.")
        return

    total = hitung_total(keranjang)
    diskon = hitung_diskon(total)
    total_bayar = total - diskon

    tampilkan_ringkasan(keranjang, total, diskon, total_bayar)  # total sebelum bayar

    dibayar = baca_pembayaran(total_bayar)
    kembalian = dibayar - total_bayar
    tampilkan_struk(keranjang, total, diskon, dibayar, kembalian)


main()
