# kalkulatornew 
import tkinter as tk
from tkinter import ttk, messagebox

class KalkulatorHematApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Kalkulator Cek Paling Hemat")
        self.root.geometry("680x520")
        self.root.resizable(False, False)
        self.root.configure(bg="#f4f6f9")

        # Daftar faktor konversi ke satuan dasar (gram, ml, pcs)
        self.konversi_satuan = {
            "gram (g)": ("Berat", 1),
            "kilogram (kg)": ("Berat", 1000),
            "ons / hektogram": ("Berat", 100),
            "mililiter (ml)": ("Volume", 1),
            "liter (L)": ("Volume", 1000),
            "pcs / lembar / butir": ("Jumlah", 1)
        }

        self.daftar_barang = []
        self.setup_ui()

    def setup_ui(self):
        # Header
        header_frame = tk.Frame(self.root, bg="#2c3e50", pady=15)
        header_frame.pack(fill="x")
        
        lbl_title = tk.Label(
            header_frame, 
            text="🛒 Kalkulator Perbandingan Harga (Cek Paling Hemat)", 
            font=("Helvetica", 14, "bold"), 
            bg="#2c3e50", 
            fg="white"
        )
        lbl_title.pack()

        # Frame Input Barang
        input_frame = tk.LabelFrame(
            self.root, 
            text=" Tambah Data Barang ", 
            font=("Helvetica", 10, "bold"), 
            bg="#f4f6f9", 
            padx=15, 
            pady=10
        )
        input_frame.pack(fill="x", padx=20, pady=15)

        # Baris 1: Nama Barang & Harga
        tk.Label(input_frame, text="Nama/Merek Barang:", bg="#f4f6f9").grid(row=0, column=0, sticky="w", pady=5)
        self.entry_nama = tk.Entry(input_frame, width=28)
        self.entry_nama.grid(row=0, column=1, padx=10, pady=5)

        tk.Label(input_frame, text="Harga (Rp):", bg="#f4f6f9").grid(row=0, column=2, sticky="w", pady=5)
        self.entry_harga = tk.Entry(input_frame, width=20)
        self.entry_harga.grid(row=0, column=3, padx=10, pady=5)

        # Baris 2: Isi/Berat & Satuan
        tk.Label(input_frame, text="Isi / Berat / Volume:", bg="#f4f6f9").grid(row=1, column=0, sticky="w", pady=5)
        self.entry_jumlah = tk.Entry(input_frame, width=28)
        self.entry_jumlah.grid(row=1, column=1, padx=10, pady=5)

        tk.Label(input_frame, text="Satuan:", bg="#f4f6f9").grid(row=1, column=2, sticky="w", pady=5)
        self.combo_satuan = ttk.Combobox(
            input_frame, 
            values=list(self.konversi_satuan.keys()), 
            state="readonly", 
            width=18
        )
        self.combo_satuan.current(0) # Default ke gram
        self.combo_satuan.grid(row=1, column=3, padx=10, pady=5)

        # Tombol Aksi
        btn_frame = tk.Frame(input_frame, bg="#f4f6f9")
        btn_frame.grid(row=2, column=0, columnspan=4, pady=10)

        btn_tambah = tk.Button(
            btn_frame, 
            text="+ Tambah ke Daftar", 
            command=self.tambah_barang, 
            bg="#27ae60", 
            fg="white", 
            font=("Helvetica", 10, "bold"),
            padx=15,
            pady=4,
            cursor="hand2"
        )
        btn_tambah.pack(side="left", padx=5)

        btn_reset = tk.Button(
            btn_frame, 
            text="Reset Semua", 
            command=self.reset_data, 
            bg="#e74c3c", 
            fg="white", 
            font=("Helvetica", 10),
            padx=15,
            pady=4,
            cursor="hand2"
        )
        btn_reset.pack(side="left", padx=5)

        # Tabel Perbandingan (Treeview)
        table_frame = tk.Frame(self.root, bg="#f4f6f9")
        table_frame.pack(fill="both", expand=True, padx=20)

        columns = ("peringkat", "nama", "harga", "kemasan", "harga_satuan", "status")
        self.tree = ttk.Treeview(table_frame, columns=columns, show="headings", height=8)
        
        self.tree.heading("peringkat", text="Rank")
        self.tree.heading("nama", text="Nama Barang")
        self.tree.heading("harga", text="Harga Total")
        self.tree.heading("kemasan", text="Isi Kemasan")
        self.tree.heading("harga_satuan", text="Harga / Satuan Dasar")
        self.tree.heading("status", text="Keterangan")

        self.tree.column("peringkat", width=45, anchor="center")
        self.tree.column("nama", width=150, anchor="w")
        self.tree.column("harga", width=100, anchor="e")
        self.tree.column("kemasan", width=95, anchor="center")
        self.tree.column("harga_satuan", width=130, anchor="e")
        self.tree.column("status", width=110, anchor="center")

        self.tree.pack(fill="both", expand=True)

        # Tag warna untuk pemenang (paling hemat)
        self.tree.tag_configure("hemat", background="#d4edda", font=("Helvetica", 9, "bold"))

        # Label Kesimpulan di Bawah
        self.lbl_kesimpulan = tk.Label(
            self.root, 
            text="Masukkan minimal 2 barang dengan kategori satuan yang sama untuk membandingkan.", 
            font=("Helvetica", 10, "bold"), 
            bg="#e9ecef", 
            fg="#333",
            pady=12
        )
        self.lbl_kesimpulan.pack(fill="x", padx=20, pady=15)

    def tambah_barang(self):
        nama = self.entry_nama.get().strip()
        harga_str = self.entry_harga.get().strip().replace(".", "").replace(",", "")
        jumlah_str = self.entry_jumlah.get().strip().replace(",", ".")
        satuan = self.combo_satuan.get()

        # Validasi Input
        if not nama:
            nama = f"Barang {len(self.daftar_barang) + 1}"

        try:
            harga = float(harga_str)
            jumlah = float(jumlah_str)
            if harga <= 0 or jumlah <= 0:
                raise ValueError
        except ValueError:
            messagebox.showerror("Input Tidak Valid", "Pastikan Harga dan Isi/Berat berupa angka lebih dari 0!")
            return

        kategori, pengali = self.konversi_satuan[satuan]

        # Cek konsistensi kategori (misal: jangan bandingkan gram dengan liter)
        if self.daftar_barang:
            kategori_pertama = self.daftar_barang[0]["kategori"]
            if kategori != kategori_pertama:
                messagebox.showwarning(
                    "Kategori Berbeda", 
                    f"Daftar saat ini membandingkan satuan {kategori_pertama}.\nReset terlebih dahulu jika ingin menghitung satuan {kategori}."
                )
                return

        # Hitung ke satuan dasar (gram, ml, atau pcs)
        jumlah_dasar = jumlah * pengali
        harga_per_dasar = harga / jumlah_dasar

        # Tentukan label satuan dasar
        satuan_dasar_label = "g" if kategori == "Berat" else ("ml" if kategori == "Volume" else "pcs")

        self.daftar_barang.append({
            "nama": nama,
            "harga": harga,
            "kemasan_teks": f"{jumlah:g} {satuan.split()[0]}",
            "kategori": kategori,
            "harga_per_dasar": harga_per_dasar,
            "satuan_dasar": satuan_dasar_label
        })

        # Bersihkan form input
        self.entry_nama.delete(0, tk.END)
        self.entry_harga.delete(0, tk.END)
        self.entry_jumlah.delete(0, tk.END)
        self.entry_nama.focus()

        self.perbarui_tabel()

    def perbarui_tabel(self):
        # Hapus isi tabel lama
        for item in self.tree.get_children():
            self.tree.delete(item)

        # Urutkan dari harga per satuan dasar termurah
        barang_urut = sorted(self.daftar_barang, key=lambda x: x["harga_per_dasar"])

        for idx, item in enumerate(barang_urut, start=1):
            harga_fmt = f"Rp {item['harga']:,.0f}".replace(",", ".")
            # Tampilkan 2 angka di belakang koma untuk harga per satuan dasar
            harga_dasar_fmt = f"Rp {item['harga_per_dasar']:,.2f} / {item['satuan_dasar']}"
            
            status = "⭐ PALING HEMAT" if idx == 1 and len(barang_urut) > 1 else ("Termurah #1" if idx == 1 else f"+{((item['harga_per_dasar'] / barang_urut[0]['harga_per_dasar']) - 1) * 100:.1f}% lebih mahal")
            tag = ("hemat",) if idx == 1 and len(barang_urut) > 1 else ()

            self.tree.insert(
                "", 
                tk.END, 
                values=(f"#{idx}", item["nama"], harga_fmt, item["kemasan_teks"], harga_dasar_fmt, status),
                tags=tag
            )

        # Update teks kesimpulan
        if len(barang_urut) >= 2:
            terhemat = barang_urut[0]
            termahal = barang_urut[-1]
            selisih_persen = ((termahal["harga_per_dasar"] - terhemat["harga_per_dasar"]) / termahal["harga_per_dasar"]) * 100
            self.lbl_kesimpulan.config(
                text=f"✅ Pilihan Paling Hemat: {terhemat['nama']} (Lebih hemat {selisih_persen:.1f}% dibanding {termahal['nama']})",
                fg="#155724",
                bg="#d4edda"
            )
        elif len(barang_urut) == 1:
            self.lbl_kesimpulan.config(
                text="Tambahkan minimal 1 barang lagi untuk melihat perbandingan.",
                fg="#333",
                bg="#e9ecef"
            )

    def reset_data(self):
        self.daftar_barang.clear()
        for item in self.tree.get_children():
            self.tree.delete(item)
        self.lbl_kesimpulan.config(
            text="Masukkan minimal 2 barang dengan kategori satuan yang sama untuk membandingkan.",
            fg="#333",
            bg="#e9ecef"
        )

if __name__ == "__main__":
    root = tk.Tk()
    app = KalkulatorHematApp(root)
    root.mainloop()
