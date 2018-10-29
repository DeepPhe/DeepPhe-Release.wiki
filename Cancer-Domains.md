
## Why Cancer Domain is Important to DeepPhe

Which parts of the ontology are used by the system is determined by which domain the system it told to expect.  Also, parts of the system contain rules specific to different domains (melanoma, breast cancer, and ovarian cancer).

By default, DeepPhe uses settings for the breast cancer domain.

To select which cancer domain to use, choose among these piper files

    DeepPhe.breast.piper
    DeepPhe.melanoma.piper
    DeepPhe.ovarian.piper

If you are creating your own piper file, use the set command within your piper file to set the domain, such as

    set Domain=Ovarian
