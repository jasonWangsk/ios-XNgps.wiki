Welcome to the ios-XNgps wiki!

1.获取 GCJ-02 标准的地理位置坐标：在高德地图或者 Google 地图中找到xxxx的经纬度坐标（GCJ-02 标准）为121.505385,31.233526，如下图：

2.获取 WGS-84 标准的地理位置坐标：利用转换工具将获取到的 GCJ-02 标准的坐标转换成 WGS-84 标准的坐标，如下图，最终获取到的 WGS-84 坐标为121.50097295,31.23555959。
转换工具http://www.dituwa.com/tool/gpxaxes

3.配置一个 GPX 格式的文件：这个文件稍后会导入到 Xcode 项目中使用，文件内容如下，注意将其中的 lat 和 lon 改成刚刚你获取到的 WGS-84 坐标。
  1.在 Xcode 中新建一个项目，并将刚刚创建的 gpx 格式文件拖入到项目中，如下图：
  2.打开 Xcode 项目的「Edit Scheme…」设置窗口，在「Run-Option-Core Location」中选中「Allow Location Simulation」，并在「Default Location」选择刚刚添加的 gpx 文件（Default Location 中默认包含了一些全世界各个国家和地区的位置，这些位置的周围一般都有一家 Apple Store），如下图：
  3.在 iPhone 真机上编译并运行此 app，此时手机的定位位置就已经变成了「xxxxx」，可以在地图 app 或者社交 app 中查看确认。

4.只要不在 Xcode 中停止运行 app，这个模拟的地理位置就可以保持一段时间，在 Xcode 中停止运行 app 或者重启手机都会恢复成真实的地理位置。