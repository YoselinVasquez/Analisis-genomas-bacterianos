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
conda install -c conda-forge -c bioconda nanofilt

# Ensamblaje de novo con flye
## Insatalar Flye
conda install -c conda-forge -c bioconda flye

# Requerimientos de MEDAKA (Pyabpoa, bcftools, samtools (v1.11), minimap2)
## Instalación
conda install bioconda::medaka


# Pulido final de la secuancia con medaka
## Instalar medaka
conda install -c conda-forge -c bioconda medaka

# Anotaciòn: Prokka
## Instalar prokka
conda install bioconda::prokka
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
        --nano-hq filtrado/barcode${i}_filtrado.fastq.gz \
        --out-dir ensamblajes/barcode${i}_flye \
        --threads 35
done



# Generar secuencias consenso: medaka
mkdir -p medaka

for i in 32 34 35 36 37 38 39
do
    echo "Procesando barcode${i}..."

    medaka_consensus \
        -i filtrado/barcode${i}_filtrado.fastq.gz \
        -d ensamblajes/barcode${i}_flye/assembly.fasta \
        -o medaka/barcode${i}_medaka \
        -t 20 \
        -m r1041_e82_400bps_sup_v5.0.0

    if [ $? -ne 0 ]; then
        echo "ERROR: barcode${i}"
        break
    fi

    echo "barcode${i} terminado correctamente."
done


# Evaluar calidad del emsamblado: QUAST
mkdir -p quast

for i in 32 34 35 36 37 38 39
do
    echo "Evaluando barcode${i}..."

    quast.py \
        medaka/barcode${i}_medaka/consensus.fasta \
        -o Quast/barcode${i}_quast \
        -t 30

    if [ $? -ne 0 ]; then
        echo "ERROR: barcode${i}"
        break
    fi

    echo "barcode${i} evaluado correctamente."
done

# Anotaciòn: Prokka
mkdir -p Prokka

for i in 32 34 35 36 37 38 39
do
    echo "Anotando barcode${i}..."

    prokka \
        --outdir Prokka/barcode${i}_prokka \
        --prefix barcode${i} \
        --kingdom Bacteria \
        --cpus 20 \
        medaka/barcode${i}_medaka/consensus.fasta

    if [ $? -ne 0 ]; then
        echo "ERROR: barcode${i}"
        break
    fi

    echo "barcode${i} anotado correctamente."
done

```
