Welcome to the StatGen_practicals wiki!
# Prepare the data and software


## Step1. Download the matched version of GCTA and SMR

### a. Download

[GCTA](https://yanglab.westlake.edu.cn/software/gcta/#Download)

[SMR](https://yanglab.westlake.edu.cn/software/smr/#Download)

For **Mac chip** please choose the "arm64" version.

### b. Unzip

For Mac, please pass the permission manually (`System Settings > Privacy & Security`).
<img width="472" alt="Screenshot 2025-07-09 at 09 22 32" src="https://github.com/user-attachments/assets/ae203ff7-aa77-45e4-ba44-badf6801841f" />


## Step2. Download the R and R studio

### a. Download

[R](https://cran.rstudio.com/)

[R studio](https://posit.co/download/rstudio-desktop/)

### b. Open the R studio and install the following R packages

    install.packages("data.table") # for faster input and output
    install.packages("CMplot") # for Manhattan plot
    library(data.table)
    library(CMplot)

## Step3. Open the terminal and download the datasets
### a. Open the terminal

RStudio `View > Move Focus to Terminal`

### b. Clone a “StatGen_practicals" folder to the current address (<1min)
    git clone https://github.com/RL-m/StatGen_practicals.git
    cd StatGen_practicals # Enter the folder
    ls # list all the datasets in the folder

<img width="202" alt="Screenshot 2025-07-09 at 13 37 08" src="https://github.com/user-attachments/assets/cefd4774-aa77-40ec-9d80-7a1cf495c447" />


## Step4. Organize your working address
### a. Prepare your working address
    pwd # shown bellow is your working address
    # Usually, it is /Users/yourname/StatGen_practicals for Mac and /c/Users/yourname/StatGen_practicals for Windows

### b. Move the downloaded software to the target folder

    mv /Where/you/download/gcta ./gcta.exe
    # For Mac, the GCTA software is usually in  /Users/yourname/Downloads/gcta-1.94.1-macOS-x86_64/gcta-1.94.1
    # For Windows, the GCTA software is usually in /c/Users/yourname/Downloads/gcta-1.94.1-Win-x86_64/gcta-1.94.1-Win-x86_64/exe/gcta64.exe
    mv /Where/you/download/smr ./smr.exe

### c. Make sure GCTA and SMR are able to run
    ./gcta.exe
    ./smr.exe

If GCTA and SMR are running normally, the following message will show up.

<img width="574" alt="Screenshot 2025-07-08 at 22 54 07" src="https://github.com/user-attachments/assets/674929a3-b57a-4bd3-b77a-6de7ca0ee6a6" />
<img width="480" alt="Screenshot 2025-07-09 at 09 31 21" src="https://github.com/user-attachments/assets/f62dbaab-c1c9-4eb0-9788-efe26ed42770" />


# Practice 1. Simulate a GWAS data
## Step1. Randomly select 5 causal variants with non-zero effect sizes on the phenotype (R)
    workAdd <- "/Your/address/StstGen_practicals" # copy your working address from Terminal `pwd` output.
    # For Windows, please change the "/c/Users" prefix to "C:/Users"
    
    setwd(workAdd) # enter the working address in R
    
    system("tar -xzvf 1kgp3_EUR.hg38.hp3.tar.gz") # unpack the genotype files
    
    # read the genotype file
    bim <- fread("1kgp3_EUR.hg38.hp3.bim",col.names=c("CHR","SNP","MOL","POS","A1","A2"), colClasses=c(rep("character",6)))
    head(bim)

<img width="252" alt="Screenshot 2025-07-09 at 08 41 02" src="https://github.com/user-attachments/assets/c006d869-3ce0-41ff-96dc-c08a3737f786" />

    # Select causal variants
    snpList <- sample(bim$SNP,5)
    # Write the snp list into a text file
    fwrite(as.data.frame(snpList),"test.snplist",row.names=F,col.names=F,quote=F)

## Step2. Simulate phenotype (GCTA) (18.13 sec)
    system("./gcta.exe --bfile 1kgp3_EUR.hg38.hp3 --simu-qt --simu-causal-loci test.snplist --simu-hsq 0.2 --out test")
    
    system("head test.phen") # the phenotype file
test.par, test.phen, and test.log will be generated

## Step3. Compute grm (GCTA) (21 sec)
    system("./gcta.exe --bfile 1kgp3_EUR.hg38.hp3 --make-grm --out test")

test.grm.N.bin, test.grm.bin, test.grm.id, and a new test.log will be generated

## Step4. Calculate heritability (GCTA) (< 1 sec)
    system("./gcta.exe --grm test --pheno test.phen --reml --out test")
    system("cat test.hsq")

test.hsq will be generated

<img width="235" alt="Screenshot 2025-07-09 at 13 32 04" src="https://github.com/user-attachments/assets/041e98fb-bde9-443f-ad3d-dab7570d8fa3" />


## Step5. Calculate PCA (GCTA) (< 1 sec)
    system("./gcta.exe --grm test --pca --out test")

test.eigenval and test.eigenvec will be generated

    # plot PCA results #
    pc <- fread("test.eigenvec")
    plot(pc$V3, pc$V4, xlab="PC1", ylab="PC2", col="red")
    pc  <-  fread("test.eigenvec")
    all <- fread("1kgp3_all.hg38.hp3.eigenvec")
    all$col <- "grey"
    all$col[all$V1 %in% pc$V1] <- "red"
    plot(all$V3, all$V4, xlab="PC1", ylab="PC2", col=all$col)

<img width="593" alt="Screenshot 2025-07-09 at 09 58 42" src="https://github.com/user-attachments/assets/8a20ca10-2153-4a92-a226-67a8ba5d8358" />

## Step6. Perform GWAS (GCTA-fastGWA)
### a. Make sparse grm (< 1 sec)
    system("./gcta.exe --grm test --make-bK-sparse 0.05 --out test")

test.grm.sp and test.grm.id will be generated

### b. Run fastGWA  (8 sec)
    system("./gcta.exe --bfile 1kgp3_EUR.hg38.hp3 --grm-sparse test --fastGWA-mlm --pheno test.phen --out test")
    system("head test.fastGWA")

test.fastGWA will be generated

<img width="825" alt="Screenshot 2025-07-09 at 10 02 22" src="https://github.com/user-attachments/assets/a8d1cdc2-349b-4eb1-a46b-572106e031d6" />

### c. Generate Manhattan plot (3 minutes)
    library(CMplot)
    # read in summary statistics
    gwas.df<- fread("test.fastGWA",header=T)
    plot.use <- as.data.frame(gwas.df[,c("SNP","CHR","POS","P")])
    class(plot.use$CHR) <- "integer"
    class(plot.use$POS) <- "integer"
    class(plot.use$P) <- "numeric"
    # draw and output
    CMplot(plot.use,type="p",plot.type="m",LOG10=TRUE,threshold=5e-8,threshold.lty=2,
       threshold.lwd=1, threshold.col="grey",amplify=TRUE,file="pdf",
       file.output=TRUE,verbose=TRUE,width=14,height=6,cex=0.8,band=0.5,
       col=c("#0073C2FF","#EFC000","#868686","#CD534C","#7AA6DC","#003C67","#8F7700","#3B3B3B","#A73030","#4A6990"))

<img width="1086" alt="Screenshot 2025-07-09 at 14 24 30" src="https://github.com/user-attachments/assets/9bd8da4f-cab9-44ab-87eb-262ccd91dca9" />



# Practice 2. SMR analysis
## Step1. Prepare the input datasets
### a. eQTL data
    system("tar -zxvf westra_eqtl.tar.gz")

westra_eqtl.besd, westra_eqtl.epi, and westra_eqtl.esi files will be extracted.

### b. GWAS summary statistics
    system("ls *.ma")

There are 3 pre-processed GWAS summary statistics in the COJO format.

<img width="170" alt="Screenshot 2025-07-09 at 10 07 29" src="https://github.com/user-attachments/assets/07674f3a-2e6e-427d-b0ad-218a28f3076d" />

### c. LD reference
1kgp3_EUR.hg38.hp3.bed, 1kgp3_EUR.hg38.hp3.bim, and 1kgp3_EUR.hg38.hp3.fam are the genotype files that can provide LD reference for SMR.

## Step2. Run SMR (SMR) (35 sec)
    # Please choose any of the 4 GWAS data for the analysis
    system("./smr.exe --bfile 1kgp3_EUR.hg38.hp3 --gwas-summary CAD_NG2022.hp3.ma --beqtl-summary westra_eqtl --maf 0.01 --thread-num 2 --out CAD")
    system("head -n3 CAD.smr")

CAD.smr and CAD.snp_failed_freq_ck.list will be generated

## Step3. Result
    smr <- fread("CAD.smr",header=T)
    significant_genes <- smr[smr$p_SMR<0.05/nrow(smr) & smr$p_HEIDI > 0.01,]
    dim(significant_genes)
    # [1] 50 21

50 genes associated with CAD passed the SMR test.

Following figure shows one of the significant CAD-associated genes: _NT5C2_

<img width="416" alt="image" src="https://github.com/user-attachments/assets/7facb283-a93a-4d7a-86e9-d5707c667712" />

We can also check the results on [SMR Portal](https://yanglab.westlake.edu.cn/smr-portal/database).

# Practice 3. GSMR analysis
## Step1. Generate exposure and outcome files
    system('echo "LDL\t/Users/yourname/StatGen_practicals/test/LDL_2021_Nature.hp3.ma" > exposure.list')
    system('echo "CAD\t/Users/maruilei/Desktop/StatGen_practicals/test/CAD_NG2022.hp3.ma" > outcome.list')
    system('echo "HDL\t/Users/maruilei/Desktop/StatGen_practicals/test/HDL_2021_Nature.hp3.ma" >> outcome.list')
    system('echo "IQ\t/Users/maruilei/Desktop/StatGen_practicals/test/IQ_NG_2018.hp3.ma" >> outcome.list')

Set LDL as the exposure. Set CAD, HDL, and IQ as outcomes.

## Step2. Run GSMR bidirection (GCTA) (62 sec)
    system("./gcta.exe --bfile 1kgp3_EUR.hg38.hp3 --gsmr-file exposure.list outcome.list --gsmr-direction 2 --effect-plot --thread-num 4 --out test")

test.gsmr, test.eff_plot.gz, test.freq.badsnps, and test.badsnps files will be generated.

## Step3. Plot SNP effects
    source("gsmr_plot.r")
    gsmr_data = read_gsmr_data("test.eff_plot.gz")
    gsmr_summary(gsmr_data)
    plot_gsmr_effect(gsmr_data, expo_str = "LDL", outcome_str = "CAD", "red") # LDL as the exposure, CAD as the outcome
    plot_gsmr_effect(gsmr_data, expo_str = "LDL", outcome_str = "HDL", "red") # LDL as the exposure, HDL as the outcome
    plot_gsmr_effect(gsmr_data, expo_str = "LDL", outcome_str = "IQ", "red") # LDL as the exposure, IQ as the outcome

<img width="302" alt="Screenshot 2025-07-09 at 14 08 28" src="https://github.com/user-attachments/assets/cf6468a3-4557-487a-a6ee-46c81971ff86" />

<img width="294" alt="Screenshot 2025-07-09 at 14 09 10" src="https://github.com/user-attachments/assets/aceb880c-9830-4c08-b933-5126f7594036" />

<img width="299" alt="Screenshot 2025-07-09 at 14 09 48" src="https://github.com/user-attachments/assets/66f82627-bdc2-4305-807b-63ecbae24fbb" />
