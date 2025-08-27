# 🗺️ Guia Rápido – Gerador de Laterais de Lotes

Bem-vindo à Wiki do projeto **Gerador de Laterais de Lotes com GeoLink**.  
Aqui você encontra instruções práticas para entender e usar o script.

---

## 📖 O que é este projeto?
Este script em **PyQGIS** converte pontos em **linhas laterais de lotes**, calcula o **comprimento** de cada lado e associa cada linha ao seu respectivo polígono por meio do campo `geolink`.  

---

## ⚙️ Pré-requisitos
- **QGIS 3.x ou superior**  
- **PyQt6** (já incluso no QGIS)  
- Um shapefile de pontos com o campo `direct`  
- Um shapefile de polígonos com o campo `geolink`  

---

## 🚀 Passo a passo de uso
1. Abra o **QGIS**.  
2. Vá em **Plugins > Python Console**.  
3. Cole o script disponível no repositório.  
4. Ajuste os caminhos de entrada/saída no topo do script:  

   ```python
   entrada_pontos = r"D:/data/consultorias/amostra_lotes_pontos.shp"
   poligonos_shp = r"D:/data/consultorias/amostra_lotes_shp.shp"
   saida_linhas  = r"D:/data/consultorias/laterais_com_geolink.shp"
