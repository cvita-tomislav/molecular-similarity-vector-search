# Pretraživanje sličnosti molekularnih podataka korištenjem vektorskih baza

## Sažetak
Rad sustavno ispituje primjenu vektorskih baza podataka za pretragu po sličnosti nad NCI-60 skupom kemijskih spojeva. 
Uspoređuju se tri pristupa generiranju vektorskih reprezentacija molekula (Morganovi otisci, ChemBERTa MLM, ChemBERTa MTR) i 
tri indeksne strukture sustava Milvus (FLAT, IVF_FLAT, HNSW). Razmatraju se 
kompromisi između brzine i točnosti, te se analizira u kojoj se mjeri pojedini 
pristup razlikuje u implicitnoj definiciji sličnosti.


## Sadržaj

- `notebook/` 
- `Data/`
- `Embeddings/` 
- `Images/`
## Podaci

Korišten je NCI-60 skup molekula u SMILES formatu, preuzet iz javnog repozitorija 
[`Rong830/UMAP_split_for_VS`](https://github.com/Rong830/UMAP_split_for_VS), 
konkretno datoteka [`clustering_id_k7.csv`](https://github.com/Rong830/UMAP_split_for_VS/blob/main/data/clustering_id_k7.csv).

Izvorni NCI-60 skup razvio je [Američki nacionalni institut za rak (NCI)](https://dctd.cancer.gov/data-tools-biospecimens/data/molecular-targets/molecular-targets), 
kao standardnu platformu za testiranje protutumorskih spojeva. Više informacija 
o samom skupu nalazi se u poglavlju 3.1 rada.

## Pokretanje

### 1. Kloniranje repozitorija
```bash
git clone https://github.com/[korisnik]/pretrazivanje-slicnosti-molekula.git
cd pretrazivanje-slicnosti-molekula
```

### 2. Postavljanje Python okruženja
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
pip install -r requirements.txt
```

### 3. Pokretanje Milvusa

Potreban je [Milvus](https://milvus.io/) server pokrenut na `localhost:19530`. 
Upute za instalaciju nalaze se u [službenoj dokumentaciji](https://milvus.io/docs/install_standalone-docker-compose.md).

```bash
docker-compose up -d
```

Milvus će biti dostupan na `localhost:19530`. Provjera da radi:
```bash
docker ps
```

Trebala bi se prikazati tri kontejnera (`milvus-etcd`, `milvus-minio`, `milvus-standalone`).

Za zaustavljanje:

```bash
docker-compose down
```

### 4. Pokretanje notebooka
```bash
jupyter notebook notebook/Pretrazivanje_slicnosti_molekularnih_podataka_koristenjem_vektorskih_baza_podataka.ipynb
```

## Modeli

Korišteni su predtrenirani ChemBERTa modeli s Hugging Face platforme:
- [`DeepChem/ChemBERTa-77M-MLM`](https://huggingface.co/DeepChem/ChemBERTa-77M-MLM)
- [`DeepChem/ChemBERTa-77M-MTR`](https://huggingface.co/DeepChem/ChemBERTa-77M-MTR)

## Generiranje embeddinga

Embeddingi nisu uključeni u repozitorij zbog veličine. Pokretanjem notebooka redom 
od početka generirat će se i pohraniti u direktorij `embeddings/`. Postupak traje 
nekoliko minuta na CPU-u za skup od ~33 000 molekula.
