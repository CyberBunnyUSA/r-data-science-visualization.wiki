
### 📂 Data Import
Double-click the .Rproj file or use File > Open Project in RStudio.
```markdown
# Data Import in R

### Using readr from tidyverse:
```r
library(readr)

# Import a CSV
data <- read_csv("data/example.csv")

# Import a tab-separated file
data_tsv <- read_tsv("data/example.tsv")
