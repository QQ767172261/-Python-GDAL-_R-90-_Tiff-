90米土壤厚度数据（2010-2018）
来源：中国高分辨率国家土壤信息格网基本属性数据集（国家地球系统科学数据中心）
制作单位：中国科学院南京土壤研究所
深度：0-5、5-15、15-30、30-60、60-100、100-200cm
格式：Tiff
空间分辨率:90米![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/fa2e0533c12149e8be996db6a2c92b47.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/bb64a028873944f7b896e5551094fcb6.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/3e4ade1b38234e7db45f00f4b0ba0ce8.png)
为了使用Python（通过GDAL库）或R语言编写脚本来批量处理Tiff文件，并执行如计算平均土壤厚度、生成统计报告等数据分析任务，下面将分别提供Python和R的具体示例代码。

### 使用Python与GDAL

首先，确保安装了`gdal`。可以通过pip安装Python GDAL包：

```bash
pip install gdal
```

以下是一个Python脚本的示例，用于读取多个Tiff文件，计算每个文件中的平均土壤厚度，并输出统计报告：

```python
import os
from osgeo import gdal
import numpy as np

def calculate_stats(file_path):
    """计算单个Tiff文件的统计信息"""
    dataset = gdal.Open(file_path)
    band = dataset.GetRasterBand(1)
    data = band.ReadAsArray()
    
    # 假设无效值为-9999
    valid_data = data[data != -9999]
    
    if len(valid_data) > 0:
        mean_thickness = np.mean(valid_data)
        std_dev = np.std(valid_data)
        max_thickness = np.max(valid_data)
        min_thickness = np.min(valid_data)
    else:
        mean_thickness, std_dev, max_thickness, min_thickness = [np.nan] * 4
    
    return mean_thickness, std_dev, max_thickness, min_thickness

def process_directory(directory_path):
    """遍历目录下的所有Tiff文件并计算统计信息"""
    stats = []
    for filename in os.listdir(directory_path):
        if filename.endswith(".tif"):
            file_path = os.path.join(directory_path, filename)
            mean, std_dev, max_val, min_val = calculate_stats(file_path)
            stats.append((filename, mean, std_dev, max_val, min_val))
    
    # 输出统计报告
    print(f"{'File':<20} {'Mean Thickness':<15} {'Std Dev':<10} {'Max Thickness':<15} {'Min Thickness':<15}")
    for stat in stats:
        print(f"{stat[0]:<20} {stat[1]:<15.2f} {stat[2]:<10.2f} {stat[3]:<15.2f} {stat[4]:<15.2f}")

# 示例调用
directory_path = 'path/to/tiff/files'
process_directory(directory_path)
```

### 使用R语言

在R中，可以使用`raster`包来处理栅格数据。首先，确保安装了必要的包：

```r
install.packages("raster")
```

以下是R语言的一个示例脚本，用于读取多个Tiff文件，计算每个文件中的平均土壤厚度，并输出统计报告：

```r
library(raster)

calculate_stats <- function(file_path) {
  # 读取栅格文件
  raster_layer <- raster(file_path)
  
  # 获取数值
  values <- getValues(raster_layer)
  
  # 假设无效值为-9999
  valid_values <- values[!is.na(values) & values != -9999]
  
  if (length(valid_values) > 0) {
    mean_thickness <- mean(valid_values)
    std_dev <- sd(valid_values)
    max_thickness <- max(valid_values)
    min_thickness <- min(valid_values)
  } else {
    mean_thickness <- NA
    std_dev <- NA
    max_thickness <- NA
    min_thickness <- NA
  }
  
  return(data.frame(mean_thickness, std_dev, max_thickness, min_thickness))
}

process_directory <- function(directory_path) {
  files <- list.files(path = directory_path, pattern = "*.tif$", full.names = TRUE)
  stats_list <- lapply(files, calculate_stats)
  
  # 将结果合并到一个数据框中
  stats_df <- do.call(rbind, stats_list)
  rownames(stats_df) <- basename(files)
  
  print(cbind(Filename = rownames(stats_df), round(stats_df, 2)))
}

# 示例调用
directory_path <- "path/to/tiff/files"
process_directory(directory_path)
```

两个脚本都实现了基本的功能：遍历指定目录下的所有Tiff文件，计算每张图像的平均土壤厚度、标准差、最大值和最小值，并打印出统计报告。你可以根据需要进一步扩展这些脚本，例如添加更多的统计指标，或者将结果保存到文件中。对于更复杂的数据分析需求，还可以考虑结合其他工具和方法，比如Pandas（对于Python）或dplyr（对于R），以便进行更深入的数据处理和可视化。
