# Program Simulasi Laju Produksi Minyak dan Penentuan Batas Keekonomian Sumur - Kelompok 6

import math

# ==============================================================================
# SUBPROGRAM 1: Input dan Validasi Parameter Awal 
# ==============================================================================
def input_parameter():
    print("=== INPUT PARAMETER SIMULASI PRODUKSI MINYAK (MODEL ARPS) ===")
    
    # Validasi Laju Produksi Awal (qi >= 0)
    while True:
        qi = float(input("Masukkan laju produksi awal, qi (barel/bulan)       : "))
        if qi >= 0:
            break
        print("[Peringatan] Laju produksi awal tidak boleh negatif. Silakan ulangi.\n")

    # Validasi Konstanta Penurunan Produksi (D > 0)
    while True:
        D = float(input("Masukkan konstanta penurunan produksi, D (per bulan) : "))
        if D > 0:
            break
        print("[Peringatan] Konstanta penurunan (D) harus bernilai positif (> 0). Silakan ulangi.\n")

    # Validasi Batas Minimum Keekonomian (q_econ >= 0)
    while True:
        q_econ = float(input("Masukkan batas minimum ekonomis, q.econ (barel/bulan): "))
        if q_econ >= 0:
            break
        print("[Peringatan] Batas minimum keekonomian tidak boleh negatif. Silakan ulangi.\n")

    return qi, D, q_econ


# ==============================================================================
# SUBPROGRAM 2: Perhitungan Laju Produksi Eksponensial Arps 
# ==============================================================================
def hitung_laju_arps(qi, D, t):
    # Rumus Arps Eksponensial: q(t) = qi * e^(-D * t)
    return qi * math.exp(-D * t)




# ==============================================================================
# SUBPROGRAM 3: Evaluasi Kondisi Keekonomian Sumur 
# ==============================================================================
def cek_ekonomis(laju_produksi, q_econ):
    if laju_produksi > q_econ:
        return True   # Masih ekonomis
    else:
        return False  # Mencapai atau di bawah batas ekonomis


# ==============================================================================
# SUBPROGRAM 4: Menampilkan Hasil Simulasi & Status Akhir 
# ==============================================================================
def tampilkan_hasil(daftar_waktu, daftar_laju, daftar_kumulatif, waktu_batas, laju_saat_henti, q_econ):
    print("\n" + "=" * 68)
    print("HASIL SIMULASI LAJU PRODUKSI MINYAK (DECLINE CURVE ANALYSIS)")
    print("=" * 68)
    print(f"{'Bulan ke-':<12} | {'Laju Produksi (barel/bln)':<26} | {'Kumulatif (barel)':<22}")
    print("-" * 68)

    # Loop untuk menampilkan seluruh data yang tersimpan dalam array (list)
    for i in range(len(daftar_waktu)):
        print(f"{daftar_waktu[i]:<12} | {daftar_laju[i]:<26.2f} | {daftar_kumulatif[i]:<22.2f}")

    print("=" * 68)

    # Ringkasan waktu batas ekonomis dan total produksi
    total_kumulatif = daftar_kumulatif[-1] if len(daftar_kumulatif) > 0 else 0.0
    print(f"Total Durasi Produksi Ekonomis : {len(daftar_waktu)} bulan")
    print(f"Total Akumulasi Produksi       : {total_kumulatif:,.2f} barel")

    # Evaluasi status akhir keberlangsungan sumur (Poin 8)
    print("\n--- EVALUASI STATUS AKHIR KEEKONOMIAN SUMUR ---")
    if waktu_batas is not None:
        print(f"Waktu Batas Ekonomis : Bulan ke-{waktu_batas}")
        print(f"Laju Saat Berhenti   : {laju_saat_henti:.2f} barel/bulan (Batas q.econ: {q_econ:.2f} barel/bulan)")
        print("Status Akhir         : TIDAK EKONOMIS (Mencapai Batas Minimum)")
        if waktu_batas == 0:
            print("Keterangan           : Sejak awal simulasi (bulan ke-0), laju produksi sudah berada pada")
            print("                       atau di bawah batas minimum sehingga sumur tidak layak diproduksikan.")
        else:
            print("Keterangan           : Produksi sumur dihentikan karena laju alir tidak lagi menutupi")
            print("                       batas minimum keekonomian berdasarkan model eksponensial Arps.")
    else:
        print("Status Akhir         : MASIH EKONOMIS")
        print("Keterangan           : Hingga batas maksimum periode simulasi, laju produksi masih")
        print("                       berada di atas batas minimum sehingga produksi layak dilanjutkan.")


# ==============================================================================
# PROGRAM UTAMA (Sekuens, Array/List, Kondisional, dan Loop)
# ==============================================================================
def main():
    # 1. Sekuens: Memanggil subprogram input & menyimpan parameter dasar
    qi, D, q_econ = input_parameter()

    # 2. Array (List Python): Menyimpan deret waktu, laju produksi, dan kumulatif
    daftar_waktu = []
    daftar_laju = []
    daftar_kumulatif = []

    # Inisialisasi variabel simulasi
    bulan = 0
    akumulasi_produksi = 0.0
    waktu_batas_ekonomi = None
    laju_saat_henti = 0.0
    batas_maks_simulasi = 600  # Batas pengaman maksimum 600 bulan (50 tahun)

    # 3. Loop: Simulasi produksi dari periode ke periode 
    while bulan <= batas_maks_simulasi:
        # Hitung laju produksi pada bulan ke-t
        laju_sekarang = hitung_laju_arps(qi, D, bulan)

        # 4. Kondisional: Evaluasi terhadap batas minimum keekonomian (q.econ)
        if cek_ekonomis(laju_sekarang, q_econ):
            # Sumur masih ekonomis -> simpan data ke dalam daftar (list)
            akumulasi_produksi += laju_sekarang
            daftar_waktu.append(bulan)
            daftar_laju.append(laju_sekarang)
            daftar_kumulatif.append(akumulasi_produksi)

            # Lanjut ke periode berikutnya
            bulan += 1
        else:
            # Laju produksi mencapai atau di bawah q.econ -> hentikan perulangan
            waktu_batas_ekonomi = bulan
            laju_saat_henti = laju_sekarang
            break

    # 5. Sekuens: Menampilkan seluruh hasil dan kesimpulan akhir 
    tampilkan_hasil(
        daftar_waktu,
        daftar_laju,
        daftar_kumulatif,
        waktu_batas_ekonomi,
        laju_saat_henti,
        q_econ
    )


if __name__ == "__main__":
    main() 
