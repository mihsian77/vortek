> 本仓库是 [brunodev85/vortek](https://github.com/brunodev85/vortek) 的 fork（LGPL-2.1），保留上游代码和构建脚本；`build.sh` 面向 Winlator 设备路径，末尾调用的 `create-asset.sh` 上游未提供。以下为上游 README。

<p align="center">
	<img src="logo.png" width="376" height="163" alt="Vortek Logo" />
</p>

# Vortek

Vortek is a library for Winlator that acts as a compatibility layer on top of the Vulkan host driver.<br>
This is the client for Vortek and the server performs various functions such as:<br>
Format emulation, SPIR-V inspection, texture decoding and more.