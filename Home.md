転換メモ
`java`
//String⇒Base64転換
String param = 'xxxx';
String BlobParm = EncodingUtil.base64Encode(Blob.ValueOf(param));
System.debug(BlobParm );

//デコード
String param1 = 'xxx';
Blob blobParam1 = EncodingUtil.base64Decode(param1);
System.debug(blobParam1.toString());

`java`