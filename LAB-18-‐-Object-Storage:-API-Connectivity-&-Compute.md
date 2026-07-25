In **Oracle Cloud Infrastructure** we can add data to an _OCI Object Storage bucket_ via the **web interface** or through the **command line interface (CLI)**. While adding data to bucket via linux compute host we prefer to compress files which consume time and utilize CPU but when compressed (using gzip/bzip2 compression algorithm) it takes less storage so investing some time on higher compression ratio can save a lots of money in long-term storage.

* **Archiving vs. Compression**

  - `tar` (Tape Archive): It does not compress files on its own. Its job is to glue multiple files and directories into a single file while preserving file permissions, directory structure, and metadata.

  - `gzip`/`bzip2`: These are compression algorithms, but they can only compress one single file at a time also they don't know how to handle directories or preserve file trees.

When we run `tar -cvf`, we get a single big file that is the exact sum of the sizes of everything inside it but when we add compression flags like `-z` or `-j` then `tar` passes that single combined file through a compression tool.

* **Compression algorithms**

  - Using `gzip` (`-z`): Fast execution and lower CPU usage which is best for routine backups but results in comparatively larger output. Output file is in `.tar.gz` or `.tgz` extension.

    ```
    # Create a gzip-compressed archive
    tar -czvf destination-file_20260725.tar.gz source
    ```
    ```
    # Extract a gzip-compressed archive
    tar -xzvf source-file_20260725.tar.gz
    ```

  - Using `bzip2` (`-j`): Slower execution, higher CPU usage, and higher compression ratio which results in comparatively smaller files which is best for long-term storage wher saving disk space is more important than the extra time it takes to compress. Output file is in `.tar.bz2` or `.tbz2` extension.

    ```
    # Create a bzip2-compressed archive
    tar -cjvf destination-file_20260725.tar.bz2 source
    ```
    ```
    # Extract a bzip2-compressed archive
    tar -xjvf source-file_20260725.tar.bz2
    ```

  - **Flag Summary for Reference**:

    - `-c`: Create archive
    - `-x`: Extract archive
    - `-z`: Process through `gzip`
    - `-j`: Process through `bzip2`
    - `-v`: Verbose output (show progress)
    - `-f`: Target file name follows immediately

