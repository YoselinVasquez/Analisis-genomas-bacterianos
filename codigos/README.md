# 1. Programas para ensamblaje: Nanopore
```r
# Se recomienda crear un ambiente nuevo dentro de conda, para cada programa instalado.

# Ver calidad de datos con nanoplot: para ver calidad de lecturas con la que se està iniciando. (opcional)
## Instalar Nanoplot
conda install -c conda-forge -c bioconda nanoplot

# Quitar adaptadores
## Istalar porechop_abi:De 
conda install -c conda-forge bioconda::porechop_abi

# Filtrado de datos con nanofilt
## Insatalar Nanofilt
conda install -c bioconda nanofilt

# Ensamblaje de novo con flye
## Insatalar Flye
conda install -c bioconda flye

# Polishing de datos con minimap2 y racon: si el basecalling fue FAST (si fue HAC o SUP pasar a medaka).
## Instalar Minimap2
conda install -c bioconda minimap2

## Instalar Racon
conda install -c bioconda racon

# Requerimientos de MEDAKA (Pyabpoa, bcftools, samtools (v1.11), minimap2)
## Instalación
pip install pyabpoa
sudo apt install bcftools
conda install -c bioconda samtools==1.11

# Pulido final de la secuancia con medaka
## Instalar medaka
conda install -c conda-forge –c bioconda medaka

```
# 2. Porechop_abi
```r
# Crear directorio de resultados porechop y trabajar todas las muestras.
mkdir -p resultados_porechop

for i in 32 34 35 36 37 38 39
do
    porechop_abi \
        -i barcode${i}_total.fastq.gz \
        -o resultados_porechop/barcode${i}_limpio.fastq.gz \
        --threads 20
done

```
# 3. Ensamblaje Nanopore
```r
# Filtrar datos: nanofilt
mkdir -p filtrado

for i in 32 34 35 36 37 38 39
do
    gunzip -c resultados_porechop/barcode${i}_limpio.fastq.gz | \
    NanoFilt \
        --logfile nanofilt_barcode${i}.log \
        -l 500 \
        -q 10 | \
    gzip > filtrado/barcode${i}_filtrado.fastq.gz
done

ls -lh filtrado/



# Ensamblado de lecturas: flye
mkdir -p ensamblajes

for i in 32 34 35 36 37 38 39
do
    flye \
        --nano-hp filtrado/barcode${i}_filtrado.fastq.gz \
        --out-dir ensamblajes/barcode${i}_flye \
        --threads 35 \
        --plasmids
done


# Generar secuencias consenso: medaka
mkdir -p consensos

for i in 32 34 35 36 37 38 39
do
    medaka_consensus \
        -i filtrado/barcode${i}_filtrado.fastq.gz \
        -d ensamblajes/barcode${i}_flye/assembly.fasta \
        -o consensos/barcode${i}_medaka \
        -t 35 \
        -m MODELO_MEDAKA
done


# Evaluar calidad del emsamblado: QUAST
mkdir -p evaluacion

for i in 32 34 35 36 37 38 39
do
    quast.py \
        consensos/barcode${i}_medaka/consensus.fasta \
        -o evaluacion/barcode${i}_quast \
        -t 20
done

```
