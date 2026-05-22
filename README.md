# ForeignTrade
İstem içerisinde modelin önce belgenin ticari dış ticaret işlemiyle ilişkili olup olmadığını belirlemesi, ticari olmayan belgeler için ypgon etiketini seçmesi ve ticari belgeler için uygun ithode alt sınıflarından birini tercih etmesi yönünde yönlendirici kurallar tanımlanmıştır. Kullanılan istem yapısının sadeleştirilmiş bir örneği aşağıda verilmiştir. Parametrik yapıdaki prompt dosyaları prompts folderında bulunmaktadır.


## Prompt Template

**Task:**  
Classify the following financial document.

### Possible Labels
- `ithode_genel`
- `ithode_mal`
- `ithode_pesin`
- `ypgon`
- `other`

### Decision Rule
1. First determine whether the document is **trade-related** or **non-trade-related**.
2. If it is **non-trade-related**, choose `ypgon`.
3. If it is **trade-related**, select the most appropriate `ITHODE` subtype.

---

### Example 1

**Document text**
"... example OCR document text ..."

**Correct label**
ypgon


---

### Example 2

**Document text**
"... example OCR document text ..."


**Correct label**
ithode_mal


---

### Document to Classify

**Document text**
"... OCR text of the document to be classified ..."


**Label**


model prediction
