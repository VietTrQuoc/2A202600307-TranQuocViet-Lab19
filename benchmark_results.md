# Kết quả Benchmark GraphRAG vs Flat RAG

- Số câu hỏi: 20
- Neo4j graph: 762 nodes, 759 edges
- Graph supported: 15
- Flat supported: 15
- Flat hallucination risk cases: 3
- Graph total tokens: 50766
- Flat total tokens: 36416
- Graph total cost (USD): 0.008159
- Flat total cost (USD): 0.006405
- Runtime benchmark (s): 151.814

## Top hub nodes
- OpenAI: degree=108
- Microsoft: degree=67
- Google LLC: degree=54
- Google: degree=42
- Nvidia: degree=38
- DeepMind: degree=29
- Elon Musk: degree=28
- Anthropic: degree=27
- Meta: degree=25
- Microsoft Corporation: degree=21

## Chi tiet theo cau hoi

### Câu 1
**Question:** OpenAI duoc thanh lap vao nam nao va boi nhung ai?

**GraphRAG (SUPPORTED):** OpenAI được thành lập vào năm 2015 và được sáng lập bởi một nhóm người, trong đó có Elon Musk.

**Flat RAG (SUPPORTED):** OpenAI được thành lập vào năm 2015 bởi Elon Musk, Sam Altman và một số nhà nghiên cứu AI khác.


### Câu 2
**Question:** Moi quan he giua OpenAI va Microsoft trong hop tac va dau tu la gi?

**GraphRAG (PARTIAL):** Mối quan hệ giữa OpenAI và Microsoft trong hợp tác và đầu tư là một sự kết hợp chiến lược, trong đó Microsoft đã đầu tư tổng cộng khoảng 13 tỷ USD vào OpenAI. Microsoft cung cấp nền tảng điện toán đám mây Azure cho OpenAI và có quyền ưu tiên cung cấp dịch vụ đám mây cho OpenAI. Hơn nữa, OpenAI chia sẻ 20% doanh thu của mình với Microsoft. Gần đây, OpenAI đã thông báo về một thỏa thuận mới với Microsoft, trong đó có việc OpenAI không còn nhận phần doanh thu từ Microsoft và đã bỏ điều khoản liên quan đến trí tuệ nhân tạo tổng quát.

**Flat RAG (SUPPORTED):** Mối quan hệ giữa OpenAI và Microsoft trong hợp tác và đầu tư là rất chặt chẽ và có nhiều khía cạnh quan trọng. Microsoft đã đầu tư hơn 13 tỷ USD vào OpenAI và cung cấp tài nguyên điện toán đám mây Azure cho tổ chức này. Sau khi OpenAI thực hiện tái cấu trúc vào năm 2025, Microsoft sở hữu 27% cổ phần trong OpenAI Group PBC, với giá trị 135 tỷ USD. 

Hai công ty đã ký kết nhiều thỏa thuận, trong đó có việc OpenAI đồng ý mua 250 tỷ USD dịch vụ Azure, và Microsoft từ bỏ quyền ưu tiên đầu tiên đối với các giao dịch mua dịch vụ đám mây trong tương lai của OpenAI. Thỏa thuận này cũng cho phép OpenAI chia sẻ 20% doanh thu với Microsoft cho đến khi đạt được trí tuệ nhân tạo tổng quát (AGI), điều này phải được xác minh bởi một hội đồng độc lập.

Vào tháng 4 năm 2026, hai công ty đã công bố một thỏa thuận mới, loại bỏ nhiều điều khoản hạn chế trong quan hệ đối tác của họ. Microsoft không còn là nhà cung cấp đám mây độc quyền, và OpenAI có thể mua dịch vụ từ các nhà cung cấp khác nếu Microsoft không cung cấp đủ năng lực. OpenAI cũng không còn nhận phần doanh thu từ Microsoft khi sử dụng công nghệ của OpenAI.

Tóm lại, mối quan hệ giữa OpenAI và Microsoft là một sự hợp tác chiến lược, với sự đầu tư lớn từ Microsoft và các thỏa thuận hợp tác nhằm thúc đẩy phát triển công nghệ AI.


### Câu 3
**Question:** Google DeepMind hinh thanh tu nhung to chuc nao truoc do?

**GraphRAG (UNSUPPORTED):** Khong du du lieu.

**Flat RAG (SUPPORTED):** Google DeepMind hình thành từ sự kết hợp của DeepMind Technologies Limited, được thành lập bởi Demis Hassabis, Shane Legg và Mustafa Suleyman vào tháng 11 năm 2010, và Google AI's Google Brain division vào tháng 4 năm 2023. DeepMind được Google mua lại vào năm 2014 trước khi trở thành Google DeepMind.


### Câu 4
**Question:** Anthropic duoc sang lap boi ai va co lien he gi voi OpenAI?

**GraphRAG (SUPPORTED):** Anthropic được thành lập bởi Dario Amodei, người đã từng giữ vị trí Phó Chủ tịch Nghiên cứu tại OpenAI. Mặc dù không có thông tin cụ thể về mối quan hệ hiện tại giữa Anthropic và OpenAI, nhưng có thể thấy rằng Dario Amodei đã có liên quan đến cả hai công ty.

**Flat RAG (SUPPORTED):** Anthropic được thành lập bởi các thành viên cũ của OpenAI, bao gồm hai anh em Daniela và Dario Amodei, vào năm 2021. Do đó, có thể nói rằng Anthropic có mối liên hệ với OpenAI thông qua sự ra đời của nó từ những người sáng lập từng làm việc tại OpenAI. Tuy nhiên, các anh em Amodei đã rời OpenAI do có sự khác biệt về định hướng.


### Câu 5
**Question:** NVIDIA dong vai tro gi trong he sinh thai AI hien dai?

**GraphRAG (SUPPORTED):** NVIDIA đóng vai trò quan trọng trong hệ sinh thái AI hiện đại bằng cách cung cấp hơn 80% GPU cho các mô hình AI, chiếm 92% thị phần GPU rời trên máy tính để bàn và laptop, và cung cấp chip cho hơn 75% trong số 500 siêu máy tính hàng đầu thế giới. Công ty cũng phát triển các sản phẩm như CUDA và GeForce GPUs, góp phần vào sự phát triển của công nghệ AI. Ngoài ra, NVIDIA đã được công nhận là một trong "Bảy người vĩ đại" của Bloomberg và có giá trị thị trường vượt qua 5 nghìn tỷ USD, cho thấy tầm ảnh hưởng và vai trò lãnh đạo của họ trong lĩnh vực công nghệ AI.

**Flat RAG (SUPPORTED):** NVIDIA đóng vai trò quan trọng trong hệ sinh thái AI hiện đại bằng cách phát triển các đơn vị xử lý đồ họa (GPU) và hệ thống trên chip (SoC) phục vụ cho các ứng dụng AI, siêu máy tính và các lĩnh vực khác. Công ty kiểm soát hơn 80% thị trường GPU được sử dụng trong việc đào tạo và triển khai các mô hình AI, đồng thời cung cấp chip cho hơn 75% trong số 500 siêu máy tính hàng đầu thế giới. NVIDIA cũng đã đầu tư vào phát triển nền tảng phần mềm CUDA, cho phép GPU thực hiện các chương trình song song quy mô lớn, từ đó thúc đẩy sự phát triển của AI và các ứng dụng tính toán hiệu suất cao.


### Câu 6
**Question:** Meta Platforms tham gia nghien cuu AI thong qua nhung nhom nao?

**GraphRAG (SUPPORTED):** Meta Platforms tham gia nghiên cứu AI thông qua các nhóm như Anthropic, Google, OpenAI, Google DeepMind, Nvidia và Microsoft.

**Flat RAG (SUPPORTED):** Meta Platforms tham gia nghiên cứu AI thông qua các nhóm như Fundamental Artificial Intelligence Research unit (FAIR) và các nhóm liên quan đến sản phẩm khác.


### Câu 7
**Question:** Sam Altman tung giu vai tro nao lien quan den OpenAI va cac to chuc khac?

**GraphRAG (SUPPORTED):** Sam Altman từng giữ vai trò CEO của OpenAI. Tuy nhiên, ông đã bị loại bỏ khỏi vị trí này và sau đó được reinstated (khôi phục) làm CEO của OpenAI. Ngoài ra, ông cũng đã tham gia vào việc gia nhập Microsoft cùng với Greg Brockman.

**Flat RAG (SUPPORTED):** Sam Altman là Giám đốc điều hành (CEO) của OpenAI từ năm 2019. Ông đồng sáng lập OpenAI vào năm 2015 và đã đóng vai trò quan trọng trong sự phát triển của công ty, bao gồm việc giám sát việc ra mắt ChatGPT vào tháng 11 năm 2022. Altman cũng từng là chủ tịch của Y Combinator từ năm 2014 đến 2019 trước khi tập trung toàn thời gian vào OpenAI. Tuy nhiên, vào năm 2023, ông đã bị Hội đồng quản trị của OpenAI sa thải nhưng sau đó đã được phục hồi chỉ sau năm ngày do phản ứng mạnh mẽ từ nhân viên và nhà đầu tư.


### Câu 8
**Question:** Elon Musk co lien he gi voi OpenAI va cac cong ty cong nghe lon?

**GraphRAG (SUPPORTED):** Elon Musk có liên hệ với OpenAI thông qua việc ông là một trong những người đồng sáng lập (cofounder) của tổ chức này. Tuy nhiên, sau đó ông đã từ chức khỏi Hội đồng Quản trị của OpenAI và đã kiện tổ chức này cùng với Sam Altman. Ngoài ra, Elon Musk cũng đã đầu tư vào một số công ty công nghệ lớn khác như Microsoft và DeepMind.

**Flat RAG (SUPPORTED):** Elon Musk có liên hệ với OpenAI thông qua việc đồng sáng lập tổ chức này vào năm 2015. Tuy nhiên, ông đã rời khỏi vị trí trong ban giám đốc vào năm 2018 do lo ngại về xung đột lợi ích với vai trò CEO của Tesla, liên quan đến phát triển AI cho xe tự lái. Musk cũng đã kiện OpenAI vào năm 2024, cáo buộc rằng tổ chức này đã vi phạm thỏa thuận sáng lập bằng cách ưu tiên lợi nhuận hơn lợi ích cho nhân loại. Ngoài ra, Musk đã thành lập xAI, một công ty con của SpaceX, nhằm tiếp tục phát triển trong lĩnh vực AI.

Musk cũng có mối quan hệ với các công ty công nghệ lớn khác như Microsoft, công ty đã đầu tư hơn 13 tỷ USD vào OpenAI và cung cấp tài nguyên điện toán đám mây Azure.


### Câu 9
**Question:** Dario Amodei lien quan nhu the nao den Anthropic va OpenAI?

**GraphRAG (SUPPORTED):** Dario Amodei là người đồng sáng lập và CEO của Anthropic, một công ty trí tuệ nhân tạo có trụ sở tại San Francisco. Trước khi thành lập Anthropic, Dario Amodei đã từng giữ vị trí Phó Chủ tịch Nghiên cứu tại OpenAI. Do đó, mối liên hệ giữa Dario Amodei với Anthropic và OpenAI là ông đã làm việc tại OpenAI trước khi đồng sáng lập Anthropic.

**Flat RAG (SUPPORTED):** Dario Amodei là một trong những người sáng lập Anthropic, công ty mà ông đồng sáng lập cùng với chị gái Daniela Amodei và các thành viên cấp cao khác từ OpenAI vào năm 2021. Trước khi thành lập Anthropic, Amodei đã làm việc tại OpenAI với vai trò phó chủ tịch nghiên cứu. Sự ra đi của ông và các thành viên khác từ OpenAI là do những khác biệt về định hướng. Gần đây, vào tháng 11 năm 2023, hội đồng quản trị của OpenAI đã tiếp cận Amodei về việc thay thế Sam Altman và khả năng sáp nhập hai công ty, nhưng Amodei đã từ chối cả hai đề nghị.


### Câu 10
**Question:** Diem giong nhau trong dinh huong an toan AI giua OpenAI va Anthropic la gi?

**GraphRAG (SUPPORTED):** Khong du du lieu.

**Flat RAG (SUPPORTED):** Dựa trên thông tin từ context, điểm giống nhau trong định hướng an toàn AI giữa OpenAI và Anthropic là cả hai tổ chức đều chú trọng vào nghiên cứu và phát triển các hệ thống AI an toàn và đáng tin cậy. Cả OpenAI và Anthropic đều nhận thức được những rủi ro tiềm ẩn của AI và cam kết phát triển công nghệ này theo hướng có lợi cho nhân loại. Anthropic nhấn mạnh tầm quan trọng của việc phát triển AI một cách có trách nhiệm, trong khi OpenAI cũng đã xác định sứ mệnh của mình là đảm bảo rằng trí tuệ nhân tạo tổng quát (AGI) "có lợi cho toàn nhân loại".


### Câu 11
**Question:** Cong ty nao trong corpus co lien quan den ha tang chip hoac compute cho AI?

**GraphRAG (SUPPORTED):** Công ty có liên quan đến hạ tầng chip hoặc compute cho AI trong corpus là Nvidia.

**Flat RAG (SUPPORTED):** Các công ty trong corpus có liên quan đến hạ tầng chip hoặc compute cho AI bao gồm:

1. **Nvidia** - Công ty này nổi tiếng với việc sản xuất các GPU (bộ xử lý đồ họa) mạnh mẽ, thường được sử dụng trong các ứng dụng AI và machine learning.
2. **Google** - Công ty này phát triển các công nghệ hạ tầng cho AI, bao gồm cả Tensor Processing Units (TPUs), một loại chip được thiết kế đặc biệt cho các tác vụ machine learning.
3. **Microsoft** - Mặc dù không được nhắc đến cụ thể về chip, nhưng công ty này cung cấp các dịch vụ điện toán đám mây và hạ tầng cho AI thông qua Azure, mà có thể bao gồm các giải pháp liên quan đến compute cho AI.

Các công ty khác trong danh sách không có thông tin rõ ràng về hạ tầng chip hoặc compute cho AI.


### Câu 12
**Question:** Nhung to chuc nao co lien he truc tiep voi Google trong mang AI?

**GraphRAG (UNSUPPORTED):** Trong context đã cung cấp, tổ chức có liên hệ trực tiếp với Google trong lĩnh vực AI là **DeepMind**.

**Flat RAG (UNSUPPORTED):** Khong du du lieu.


### Câu 13
**Question:** OpenAI co nhung moi quan he hop tac noi bat nao duoc de cap trong corpus?

**GraphRAG (PARTIAL):** OpenAI có những mối quan hệ hợp tác nổi bật nào được đề cập trong corpus?

1. **Microsoft**: OpenAI đã ký kết nhiều thỏa thuận hợp tác với Microsoft, bao gồm việc Microsoft đầu tư $13 tỷ vào OpenAI và cung cấp nền tảng điện toán đám mây Azure. OpenAI cũng đã chia sẻ 20% doanh thu của mình với Microsoft và có quyền cung cấp dịch vụ đám mây.

2. **AMD**: OpenAI đã công bố thỏa thuận hợp tác với AMD.

Ngoài ra, OpenAI cũng hợp tác với các tổ chức khác, nhưng không có thông tin cụ thể nào được nêu rõ trong corpus.

**Flat RAG (SUPPORTED):** OpenAI có một số mối quan hệ hợp tác nổi bật được đề cập trong corpus. Đáng chú ý nhất là:

1. **Microsoft**: Microsoft đã đầu tư hơn 13 tỷ USD vào OpenAI và cung cấp tài nguyên điện toán đám mây Azure cho tổ chức này.

2. **Broadcom**: Vào năm 2024, OpenAI bắt đầu hợp tác với Broadcom để thiết kế một chip AI tùy chỉnh, nhằm giảm sự phụ thuộc vào GPU của Nvidia.

Ngoài ra, OpenAI cũng đã bị chỉ trích vì việc thuê Sama để chú thích các bộ dữ liệu, điều này đã gây ra nhiều tranh cãi về điều kiện làm việc của nhân viên.


### Câu 14
**Question:** Anthropic nhan dau tu hoac hop tac voi nhung cong ty nao?

**GraphRAG (SUPPORTED):** Anthropic đã hợp tác hoặc nhận đầu tư từ Amazon và Microsoft.

**Flat RAG (UNSUPPORTED):** Khong du du lieu.

- Ghi chú: Flat RAG có rủi ro ảo giác cao hơn GraphRAG ở câu này.

### Câu 15
**Question:** Su khac biet ve mo hinh to chuc giua phong nghien cuu va cong ty san pham AI trong corpus la gi?

**GraphRAG (SUPPORTED):** Khong du du lieu.

**Flat RAG (SUPPORTED):** Mô hình tổ chức giữa phòng nghiên cứu và công ty sản phẩm AI khác nhau chủ yếu ở mục tiêu và cách tiếp cận của họ. 

Phòng nghiên cứu AI, như OpenAI và Google DeepMind, thường tập trung vào việc phát triển công nghệ mới, khám phá các khía cạnh lý thuyết và ứng dụng của AI, và nghiên cứu các rủi ro liên quan đến AI. Họ có thể hoạt động dưới hình thức phi lợi nhuận hoặc tổ chức nghiên cứu, với mục tiêu thúc đẩy sự hiểu biết và phát triển bền vững trong lĩnh vực AI.

Ngược lại, công ty sản phẩm AI, như OpenAI sau khi chuyển đổi thành công ty lợi nhuận, tập trung vào việc phát triển và thương mại hóa các sản phẩm AI cụ thể, như các mô hình ngôn ngữ hoặc công cụ AI cho doanh nghiệp. Họ có xu hướng chú trọng vào việc tạo ra doanh thu và phát triển các giải pháp ứng dụng cho thị trường.

Tóm lại, phòng nghiên cứu thường nhấn mạnh vào nghiên cứu và phát triển lý thuyết, trong khi công ty sản phẩm tập trung vào việc áp dụng công nghệ để tạo ra giá trị kinh tế.


### Câu 16
**Question:** Nhung nhan vat nao xuat hien trong nhieu thuc the nhat cua do thi?

**GraphRAG (SUPPORTED):** Trong context đã cung cấp, nhân vật xuất hiện trong nhiều thực thể nhất của đồ thị là "Twitter", vì nó được đề cập hai lần với các mối quan hệ khác nhau (REBRANDED_AS và ACQUIRED).

**Flat RAG (SUPPORTED):** Những nhân vật xuất hiện trong nhiều thực thể nhất của đồ thị là:

1. OpenAI
2. Sam Altman
3. Microsoft
4. Nvidia
5. Anthropic
6. Google DeepMind
7. Google
8. Meta Platforms
9. Elon Musk
10. Dario Amodei

Các nhân vật này đều có liên quan đến nhiều tổ chức và thực thể trong ngữ cảnh đã cung cấp.


### Câu 17
**Question:** Co chuoi lien ket 2-hop nao noi Microsoft toi Anthropic khong?

**GraphRAG (SUPPORTED):** Không đủ dữ liệu.

**Flat RAG (UNSUPPORTED):** Không đủ dữ liệu.

- Ghi chú: Flat RAG có rủi ro ảo giác cao hơn GraphRAG ở câu này.

### Câu 18
**Question:** Co the rut ra nhung cum he sinh thai AI lon nao tu do thi hien tai?

**GraphRAG (SUPPORTED):** Dựa trên thông tin trong ngữ cảnh, có thể rút ra một số cụm hệ sinh thái AI lớn hiện tại như sau:

1. **Anthropic**: Được quản lý bởi Long-Term Benefit Trust, nơi có sự tham gia của Dario Amodei, người đồng sáng lập và CEO của Anthropic.

2. **OpenAI**: Một trong những tổ chức phát triển AI hàng đầu, đã phát triển nhiều sản phẩm như GPT, DALL-E, và ChatGPT. OpenAI cũng có mối quan hệ đối tác chặt chẽ với Microsoft.

3. **Microsoft**: Là một trong những nhà đầu tư lớn nhất vào OpenAI, cung cấp nền tảng điện toán đám mây Azure và có nhiều sản phẩm AI như Copilot Cowork.

4. **Claude**: Một dòng mô hình ngôn ngữ lớn, được phát triển bởi Anthropic, sử dụng kỹ thuật AI hiến pháp.

5. **Cowork**: Giao diện người dùng đồ họa cho AI, nhắm đến người dùng không chuyên.

Những cụm hệ sinh thái này đều có sự kết nối và tương tác lẫn nhau trong lĩnh vực phát triển công nghệ AI.

**Flat RAG (UNSUPPORTED):** Không đủ dữ liệu.

- Ghi chú: Flat RAG có rủi ro ảo giác cao hơn GraphRAG ở câu này.

### Câu 19
**Question:** Trong corpus, cong ty nao vua lam nghien cuu nen tang vua thuong mai hoa san pham AI?

**GraphRAG (SUPPORTED):** Công ty vừa làm nghiên cứu nền tảng vừa thương mại hóa sản phẩm AI là OpenAI.

**Flat RAG (SUPPORTED):** Công ty vừa làm nghiên cứu nền tảng vừa thương mại hóa sản phẩm AI trong corpus là OpenAI.


### Câu 20
**Question:** Nhung cau tra loi nao Flat RAG de ao giac hon GraphRAG theo ngu canh truy xuat?

**GraphRAG (UNSUPPORTED):** Khong du du lieu.

**Flat RAG (UNSUPPORTED):** Khong du du lieu.

