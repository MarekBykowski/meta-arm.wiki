## Yocto release

We yet having `nanbield` release and shall be using the obsolete docs from here https://docs.yoctoproject.org/nanbield//index.html

## SDK and eSDK

![image](https://github.com/user-attachments/assets/e141af46-5a8d-4ae1-8bbd-10dc72614e3a)

### SDK

### eSDK

eSDK may need `nativesdk` recipes (aka packages). Each recipe can be created a `nativesdk` variant by adding the following
```
BBCLASSEXTEND = "nativesdk"
```
So that typically do not do `find` for `nativesdk*myrecipe*.bb` as you may not find it. However `Yocto` offers creation ONLY the `native` recipes with `nativesdk-myrecipe.bb` inherits the `nativesdk class` `BBCLASSEXTEND = "nativesdk"`
```

## Backup builder