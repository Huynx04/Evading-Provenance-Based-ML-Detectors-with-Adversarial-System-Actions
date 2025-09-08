# Evading Provenance-Based ML Detectors with Adversarial System Actions-nhom

Các hiện tượng giả tạo về khả năng tái tạo trong bài báo Tránh các máy dò ML dựa trên nguồn gốc bằng các hành động của hệ thống đối nghịch .

## Tổng quan


## Cấu trúc thư mục

| Folder | Description|
| -------|-----------|
| `gadget-finder`| Thư mục chứa mã và dữ liệu để thực thi thuật toán tìm tiện ích. |
| `intrusion-detection-system`| Thư mục chứa mã và tệp dữ liệu để thực thi IDS. |

### Thiết lập môi trường

Sử dụng `conda` trình quản lý môi trường python. Cài đặt các phụ thuộc của dự án từ [provng.yml](provng.yml) bằng lệnh này:

```bash
conda env update --name provng --file provng.yml
```

Kích hoạt môi trường conda trước khi chạy thử nghiệm bằng cách chạy lệnh này

```bash
conda activate provng
```

### Công cụ tìm kiếm tiện ích

* [Gadget Finder](gadget-finder/gadget-finder.py)
  * Tìm các chuỗi tiện ích có thể có giữa hai chương trình như được xác định trong [input.csv](gadget-finder/input.csv)
  * Bạn có thể kiểm tra mẫu đầu ra trong thư mục [output](gadget-finder/output).
  
Chạy tập lệnh tìm tiện ích:

```bash
python gadget-finder.py -i input.csv -p FrequencyDB/SAMPLE_WINDOWS_FREQUENCY_DB.csv -o output/gadgets.txt
```

### IDS dựa trên đường dẫn

#### SIGL[[1]](#references)

* [sigl](intrusion-detection-system/path-based/sigl.py)
  * Tập lệnh trình điều khiển cho SIGL, là IDS dựa trên Autoencoder có khả năng phát hiện các đường dẫn bất thường.
  * Các đoạn văn nguyên nhân mẫu và vectơ đặc trưng cho Enterprise APT có sẵn trong thư mục [sample-enterprise-data](intrusion-detection-system/path-based/sample-enterprise-data).
  
Chạy tập lệnh SIGL:

```bash
python sigl.py
```

#### ProvDetector[[2]](#references)

* [provdetector](intrusion-detection-system/path-based/provdetector.py)
  * Tập lệnh trình điều khiển cho ProvDetector, đây là IDS dựa trên LOF có khả năng phát hiện các đường dẫn bất thường.
  * Sample causal paragraphs and feature vectors for Enterprise APT available in [sample-enterprise-data](intrusion-detection-system/path-based/sample-enterprise-data) directory.
  
Chạy tập lệnh ProvDetector:

```bash
python provdetector.py
```

### IDS dựa trên đồ thị

#### S-GAT

* [S-GAT](intrusion-detection-system/graph-based/gnnDriver.py)
  * Tập lệnh trình điều khiển cho S-GAT, là IDS dựa trên GNN phát hiện đồ thị bất thường bằng cách sử dụng cấu trúc đồ thị và các thuộc tính, ví dụ: loại nút/cạnh.
  * Chạy [download_sample_supply_chain_data.sh](intrusion-detection-system/graph-based/download_sample_supply_chain_data.sh) để tải xuống và giải nén dữ liệu Supply-Chain APT mẫu từ [Google Drive](https://drive.google.com/file/d/1Jz0ZuiZlUEZdAgqlnfmpN2_X0Cms6Sl8/view?usp=sharing)
  * Điểm F1 trung bình có trọng số trên dữ liệu được cung cấp với mô hình được cung cấp phải là 0,88.
  
Chạy tập lệnh S-GAT:

```bash
python gnnDriver.py gat -if 5 -hf 10 -lr 0.001 -e 20 -n 5 -bs 128 -bi -s
```

#### Prov-GAT

* [Prov-GAT](intrusion-detection-system/graph-based/gnnDriver.py)
  * Tập lệnh trình điều khiển cho Prov-GAT, là IDS dựa trên GNN phát hiện đồ thị bất thường bằng cách sử dụng các thuộc tính nút và cạnh trên các tính năng được sử dụng bởi tính năng S-GAT.
  * Chạy [download_sample_supply_chain_data.sh](intrusion-detection-system/graph-based/download_sample_supply_chain_data.sh) để tải xuống và giải nén dữ liệu Supply-Chain APT mẫu từ [Google Drive](https://drive.google.com/file/d/1Jz0ZuiZlUEZdAgqlnfmpN2_X0Cms6Sl8/view?usp=sharing)
  * Điểm F1 trung bình có trọng số trên dữ liệu được cung cấp với mô hình được cung cấp phải là 0,95.

Chạy tập lệnh Prov-GAT:

```bash
python gnnDriver.py gat -if 768 -hf 10 -lr 0.001 -e 20 -n 5 -bs 128 -bi
```

#### Biểu đồ ProvNinja

* [ProvNinja-Graph](intrusion-detection-system/graph-based/provninjaGraph.py)
  * Tập lệnh điều khiển cho ProvNinja-Graph là trình tạo ví dụ đối kháng.
  * Chạy [download_sample_supply_chain_data.sh](intrusion-detection-system/graph-based/download_sample_supply_chain_data.sh) để tải xuống và giải nén dữ liệu Supply-Chain APT mẫu từ [Google Drive](https://drive.google.com/file/d/1Jz0ZuiZlUEZdAgqlnfmpN2_X0Cms6Sl8/view?usp=sharing)
  * Đầu ra sẽ nằm trong thư mục [adversarial_examples](intrusion-detection-system/graph-based/adversarial_examples).
  * Tỷ lệ trốn tránh phải xấp xỉ 168/198 kết quả dương tính thực đối với dữ liệu được cung cấp với các mô hình được cung cấp.

Chạy tập lệnh ProvNinja-Graph:

```bash
python provninjaGraph.py
```

## Tài liệu tham khảo 

[1] X. Han, X. Yu, T. Pasquier, et al., “_Sigl: Securing software installations through deep graph learning_,” in
USENIX Security Symposium (SEC), 2021. <br>
[2] Q. Wang, W. U. Hassan, D. Li, et al., “_You Are What
You Do: Hunting Stealthy Malware via Data Provenance Analysis_,” in Network and Distributed System
Security Symposium (NDSS), Feb. 2020. <br>
