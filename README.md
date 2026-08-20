# SS07 - EX3: Khac phuc Bad Chunking Strategy

## Phan tich loi sai va hien tuong

Loi cot loi nam o cau hinh:

```java
TokenTextSplitter splitter = new TokenTextSplitter(100, 0, 1, 1000, true);
```

`chunkSize = 100` qua nho doi voi tai lieu Markdown nghiep vu dai nhu CRM Guideline. Mot quy trinh bao hanh thuong gom nhieu phan lien ket voi nhau: dieu kien ap dung, moc thoi gian, loai loi, ket qua xu ly, ngoai le va buoc leo thang. Neu cat moi chunk chi khoang 100 token, mot cau hoi nhu "thiet bi bi soc man hinh sau 7 ngay mua thi duoc doi moi hay sua chua?" co the can thong tin nam rai rac o nhieu cau hoac nhieu bullet gan nhau.

`overlap = 0` lam van de nghiem trong hon. Khi khong co phan chong lan, thong tin o ranh gioi cat bi tach roi:

- Chunk A co the chua dieu kien: "Trong 7 ngay dau sau khi mua..."
- Chunk B co the chua ket luan: "...neu loi man hinh do nha san xuat thi doi moi, neu do va dap thi sua chua tinh phi."

Khi truy hoi vector, query cua nguoi dung co the chi keo ve mot trong hai chunk. Chunk duoc lay ve khong du ngu canh, nen chatbot de tra loi "tai lieu khong de cap" hoac suy luan sai. Day la **semantic loss**: thong tin van ton tai trong tai lieu goc, nhung bi chia nho sai cach nen mat y nghia khi retrieval.

## Giai phap cau hinh Chunking toi uu

Voi tai lieu quy trinh CRM, nen dung chunk co kich thuoc lon hon va co overlap:

- `chunkSize`: khoang **500 token** de mot chunk co du dieu kien, quy trinh va ket luan xu ly.
- `overlap`: khoang **80-100 token** de giu ngu canh o ranh gioi, tranh tach roi cac bullet/cau lien tiep.
- Giu metadata nguon tai lieu de khi truy hoi co the trace ve section goc.
- Uu tien cat theo cau truc Markdown truoc, sau do moi cat theo token neu section qua dai. Cach nay giu duoc heading va ngu canh nghiep vu.

Muc tieu khong phai tao chunk cang lon cang tot. Chunk qua lon lam vector bi loang chu de va giam do chinh xac. Voi CRM Guideline, 500 token va overlap 100 token la can bang hop ly giua do day ngu canh va do tap trung cua embedding.

## Ma nguon Java de xuat sau khi refactor

```java
package com.rikkei.crm.ingestion;

import java.util.List;

import org.springframework.ai.document.Document;
import org.springframework.ai.reader.markdown.MarkdownDocumentReader;
import org.springframework.ai.transformer.splitter.TokenTextSplitter;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.core.io.Resource;
import org.springframework.stereotype.Service;

@Service
public class DocumentIngestionService {

    private static final int CHUNK_SIZE_TOKENS = 500;
    private static final int OVERLAP_TOKENS = 100;
    private static final int MIN_CHUNK_SIZE_CHARS = 200;

    @Autowired
    private VectorStore vectorStore;

    public void ingest(Resource resource) {
        MarkdownDocumentReader reader = new MarkdownDocumentReader(resource);
        List<Document> rawDocs = reader.read();

        TokenTextSplitter splitter = TokenTextSplitter.builder()
                .withChunkSize(CHUNK_SIZE_TOKENS)
                .withOverlapSize(OVERLAP_TOKENS)
                .withMinChunkSizeChars(MIN_CHUNK_SIZE_CHARS)
                .withKeepSeparator(true)
                .build();

        List<Document> splitDocs = splitter.apply(rawDocs);

        vectorStore.accept(splitDocs);
    }
}
```

Neu phien ban Spring AI dang dung chua co builder hoac tham so `overlap`, nen nang cap version hoac bo sung custom splitter co overlap. Diem quan trong ve mat thiet ke la **khong dung chunk 100 token va overlap 0** cho tai lieu quy trinh co nhieu dieu kien lien ket.
"# SS_07_EX_3" 
