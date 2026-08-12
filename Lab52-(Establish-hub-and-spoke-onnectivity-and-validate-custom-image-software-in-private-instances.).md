# Dynamic Routing Gateway (DRG)

A **Dynamic Routing Gateway (DRG)** is a virtual router that connects your Oracle Cloud Infrastructure (OCI) networks to external networks and other cloud resources. It acts as a centralized routing hub for cloud-native topologies.

## 1. Centralized Network Hub Capabilities

- **Intra-Region Connectivity**
  * **VCN-to-VCN Peering**: Connects multiple Virtual Cloud Networks within the same geographical region.
  * **Tenancy-to-Tenancy Routing**: Connects separate networks owned by completely different business units or corporate organizations.

- **Inter-Region Connectivity**
  * **Cross-Region Peering**: Links remote VCNs across different geographical OCI regions using cloud-backbone remote peering connections.



## 2. On-Premises Connectivity Options

* **Site-to-Site VPN**: Connects your physical corporate office securely over the public internet using encrypted IPSec tunnels.
* **FastConnect**: Provides a dedicated, private, and high-throughput physical circuit directly to your on-premises data centre.





# Create drg from console

1.
<img width="1366" height="615" alt="image" src="https://github.com/user-attachments/assets/541c4d5f-3bc1-42ab-94e1-6ce4314dc36b" />

2.
<img width="1366" height="615" alt="image" src="https://github.com/user-attachments/assets/8d8f80ae-393f-406f-a169-17924b6b0099" />

3.
<img width="1366" height="615" alt="image" src="https://github.com/user-attachments/assets/880c83be-8af5-439f-973e-0e6fa247e61a" />

4.
<img width="1366" height="615" alt="image" src="https://github.com/user-attachments/assets/f9043372-e2b1-45da-aa23-418e1d0b9004" />

5.
<img width="1366" height="615" alt="image" src="https://github.com/user-attachments/assets/5b3cc3f5-21e9-410b-a706-b58037a509c5" />


# Attach drg in both vcn

**hub vcn**

1.
<img width="1366" height="615" alt="image" src="https://github.com/user-attachments/assets/1cba67bf-9ea0-4deb-9f27-41f5cd3af833" />

2.
<img width="1366" height="615" alt="image" src="https://github.com/user-attachments/assets/9aefb537-99db-4cbf-b371-414f14348f1f" />

3.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2d840c63-92d5-497c-8611-f4e670492507" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/761229bb-b7d1-4c3f-92d0-f99171f45063" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/60bf74d5-c417-404d-8b0b-c8bb7a12a4e6" />

4.
<img width="1366" height="615" alt="image" src="https://github.com/user-attachments/assets/d7c3fc81-8e4b-4a49-9be4-cab57d9b863b" />

5.
<img width="1360" height="550" alt="image" src="https://github.com/user-attachments/assets/2592217a-3c7c-4a18-b277-94afe977a5c7" />

6.
<img width="1360" height="550" alt="image" src="https://github.com/user-attachments/assets/845da011-4881-48c1-8f8e-87496f84f5a9" />
<img width="1360" height="550" alt="image" src="https://github.com/user-attachments/assets/569decc9-e351-40d3-afea-24848eb2a2a1" />


**spoke1 vcn**

1.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/36e857bb-43c5-498e-a11b-529e7f90f8b8" />

2.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0b585e9d-df05-48eb-9f63-9c31d48b2f12" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/37dde65d-1056-4f67-9198-df17d6d156c9" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/39130a00-85c2-4a77-b2fe-ee8ca508c1a1" />

3.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7d37f600-9508-4184-b5f5-20a49e476e2f" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/94ea071c-463f-4f22-9377-3c6b8a2a430d" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/69d689ed-2359-41e7-ac8e-fe9fcd0893ab" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b0e750e4-7957-4ef5-aa80-798c6a03fb5d" />







# Custom image creating

1.
<img width="1188" height="488" alt="image" src="https://github.com/user-attachments/assets/f08efaa9-9744-46b2-9e1e-02ffb4070883" />

2.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4bbb56cf-0794-4444-8296-25b7ad44e466" />

3.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c8c561c1-ab9a-473e-ac97-76c79a2c6260" />

4.
<img width="1131" height="145" alt="image" src="https://github.com/user-attachments/assets/0a5cebbe-3b2e-4f7c-a99b-71a47f016af9" />

5.
<img width="1192" height="394" alt="image" src="https://github.com/user-attachments/assets/75775707-0077-429c-8a65-83043d5056e2" />

6.
<img width="1192" height="394" alt="image" src="https://github.com/user-attachments/assets/edc392f4-a26f-4937-a81f-d4b031cb604c" />

7.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/26eccd17-2ce8-42f6-bc17-c62de173bf95" />

8.
<img width="857" height="570" alt="image" src="https://github.com/user-attachments/assets/3a0794d1-d01a-4efa-926f-50df026e64aa" />

9.
<img width="1366" height="572" alt="image" src="https://github.com/user-attachments/assets/2e452d8b-6697-4e4f-af17-dedfba00bc57" />

10.
<img width="1366" height="572" alt="image" src="https://github.com/user-attachments/assets/e34ef5ea-40c0-4fc4-a253-ceb063f46022" />

11.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5e5b8a08-37ca-49c0-b2ad-a5788a7f9703" />


# Connect spoke from laptop through hub

1.
<img width="1366" height="345" alt="image" src="https://github.com/user-attachments/assets/613e3554-e118-4d22-9579-8ab436b899ec" />

2.
<img width="924" height="731" alt="image" src="https://github.com/user-attachments/assets/cb888d95-0b6f-4aed-971f-41dbee56987e" />

3.
<img width="1083" height="401" alt="image" src="https://github.com/user-attachments/assets/9e094bb0-108a-4210-91e9-470d03a9d048" />

4.
<img width="1263" height="232" alt="image" src="https://github.com/user-attachments/assets/c5e44d37-3e34-4cd4-bdd4-8319965c25fd" />




# Visual
<img width="1366" height="615" alt="image" src="https://github.com/user-attachments/assets/d8012fe6-a70b-43ff-80dc-d085634fcaf1" />
 


