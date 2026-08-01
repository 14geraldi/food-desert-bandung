import streamlit as st
import folium
from streamlit_folium import st_folium

# Konfigurasi Halaman Streamlit
st.set_page_config(page_title="Peta Food Desert Bandung", layout="wide")

# 3a. Penambahan Konteks: Judul Peta
st.title("🗺️ Peta Interaktif Analisis Food Desert dan Aksesibilitas Pasar Rakyat di Kota Bandung")
st.markdown("""
Peta ini memvisualisasikan area **Food Desert** (kawasan sulit akses pangan segar) dan jangkauan pasar tradisional di Kota Bandung. 
Gunakan panel di sebelah kiri untuk melihat legenda, dan kontrol layer di ujung kanan atas peta untuk menyalakan/mematikan data.
""")

# Setup Sidebar untuk Legenda
with st.sidebar:
    st.header("📌 Legenda Peta")
    st.markdown("""
    - 🟢 **Pasar Rakyat:** Akses Pangan Segar
    - ⚪ **Minimarket:** Makanan Ultra-Proses
    - 🟩 **Buffer 1 KM:** Jangkauan Pasar (Aman)
    - 🟥 **Food Desert:** Area Perlu Intervensi
    """)
    st.info("💡 **Tips:** Klik pada marker atau area poligon di peta untuk melihat detail informasi (Pop-up).")

# Inisialisasi Peta (Berpusat di Kota Bandung)
# control_scale=True akan menambahkan Skala Peta di sudut kiri bawah
m = folium.Map(location=[-6.9147, 107.6098], zoom_start=12, control_scale=True)

# 2b. Layer Control: Pembuatan Grup Layer (Feature Groups)
fg_buffer = folium.FeatureGroup(name="🟩 Buffer Pasar (1 KM)")
fg_desert = folium.FeatureGroup(name="🟥 Food Desert Area")
fg_pasar = folium.FeatureGroup(name="🟢 Pasar Rakyat")
fg_mini = folium.FeatureGroup(name="⚪ Minimarket/Supermarket")

# --- SIMULASI DATA (Ganti bagian ini dengan geopandas.read_file('data.geojson') jika ada data asli) ---

# Data Dummy Pasar Rakyat (1a & 2a)
pasar_data = [
    {"nama": "Pasar Kosambi", "jam": "04:00 - 17:00", "kapasitas": "Sedang", "lat": -6.9186, "lon": 107.6234},
    {"nama": "Pasar Sederhana", "jam": "03:00 - 16:00", "kapasitas": "Besar", "lat": -6.8920, "lon": 107.5980}
]

# Data Dummy Minimarket (1b)
mini_data = [
    {"nama": "Minimarket A", "lat": -6.9200, "lon": 107.6300},
    {"nama": "Minimarket B", "lat": -6.9050, "lon": 107.6800}, # Minimarket di area Cibiru/Arcamanik
]

# Data Dummy Food Desert Poligon (1d & 2a) - Contoh area Arcamanik/Cibiru
food_desert_polygon = [
    [-6.9000, 107.6700], [-6.9000, 107.7000], 
    [-6.9300, 107.7000], [-6.9300, 107.6700]
]

# --- PROSES MEMASUKKAN DATA KE PETA ---

# 1c. Buffer 1 KM (Poligon Hijau Transparan)
for pasar in pasar_data:
    folium.Circle(
        location=[pasar["lat"], pasar["lon"]],
        radius=1000, # Radius 1 KM
        color="green",
        weight=1,
        fill=True,
        fill_color="green",
        fill_opacity=0.2,
        popup=f"Area Cakupan 1 KM dari {pasar['nama']}"
    ).add_to(fg_buffer)

# 1d. Food Desert (Poligon Merah)
# Popup Info: Nama Kelurahan, Estimasi KK, Status
popup_desert = folium.Popup(
    "<b>Kelurahan:</b> Arcamanik / Cibiru<br>"
    "<b>Estimasi Jumlah KK:</b> 1,500 KK<br>"
    "<b>Status:</b> <span style='color:red;'>Food Desert (Tidak Terlayani)</span>",
    max_width=300
)
folium.Polygon(
    locations=food_desert_polygon,
    color="red",
    weight=2,
    fill=True,
    fill_color="red",
    fill_opacity=0.4,
    popup=popup_desert
).add_to(fg_desert)

# 1a. Pasar Rakyat (Titik Hijau) & Popup Info
for pasar in pasar_data:
    popup_html = f"""
    <b>Nama Pasar:</b> {pasar['nama']}<br>
    <b>Jam Operasional:</b> {pasar['jam']}<br>
    <b>Kapasitas:</b> {pasar['kapasitas']}
    """
    folium.Marker(
        location=[pasar["lat"], pasar["lon"]],
        popup=folium.Popup(popup_html, max_width=250),
        icon=folium.Icon(color="green", icon="shopping-cart", prefix='fa'),
        tooltip=pasar["nama"]
    ).add_to(fg_pasar)

# 1b. Minimarket (Titik Abu-abu)
for mini in mini_data:
    folium.Marker(
        location=[mini["lat"], mini["lon"]],
        popup=mini["nama"],
        icon=folium.Icon(color="lightgray", icon="basket-shopping", prefix='fa'),
        tooltip="Minimarket"
    ).add_to(fg_mini)

# Menambahkan semua Feature Group ke dalam Peta
fg_buffer.add_to(m)
fg_desert.add_to(m)
fg_pasar.add_to(m)
fg_mini.add_to(m)

# Menambahkan Layer Control agar layer bisa di-toggle (dinyalakan/dimatikan)
folium.LayerControl(position='topright').add_to(m)

# Menampilkan peta di Streamlit
st_folium(m, width=1200, height=600, returned_objects=[])

# Tambahan: Catatan Kaki
st.caption("Data yang ditampilkan pada peta ini adalah data simulasi. Silakan hubungkan dengan GeoJSON hasil ekspor QGIS Anda.")
