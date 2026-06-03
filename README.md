
provincias<-read_xlsx("cpv_viv_educ_2010_prov.xlsx")
prov_matriz<-data.matrix(provincias[,c(2,3,5,6,7,10,26:32)])
rownames(prov_matriz)<-as.matrix(provincias[,1])

library(factoextra)
library(FactoMineR)

#Cluster Jerárquico
prov_matriz_esc<-scale(prov_matriz)
boxplot(prov_matriz_esc)
HCPC(as.data.frame(prov_matriz_esc),metric="euclidea",method="single")
HCPC(as.data.frame(prov_matriz_esc),metric="euclidea",method="complete")
HCPC(as.data.frame(prov_matriz_esc),metric="euclidea",method="ward")        
