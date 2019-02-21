# OpenMC能够使用几何绘图模式生成二维剖面图或者三维视图。
  几何绘图模式需要[plots.xml](https://openmc.readthedocs.io/en/latest/io_formats/plots.html#io-plots)文件的存在，该文件会指示应创建哪些绘图。<br>
  要创建此文件，需要借助python API创建一个或多个openmc.plot 实例，将它们添加到openmc.Plots集合中，然后使用该 Plots.export_to_xml转换成plots.xml文件。
## 二维剖面图
默认情况下，openmc.Plot创建实例时，表示会创建剖面图。一般来情况您需要确定图形的中心点（Plot.origin），每个方向上绘图的宽度，以及每个方向上使用的像素（Plot.pixels）。例如，在一个平行z轴的x y平面上，以（5.0,2.0,3.0）为中心，宽度为（50.，50.)和400x400像素的剖面图：<br>
> <strong>plot1 = openmc.Plot( ) <br>
> plot1.origin = ( 5.0, 2.0, 3.0 ) <br>
> plot1.width = (50., 50.) <br>
> plot1.pixels = (400, 400) </strong><br><br> 

<strong>注意 :</strong> openmc.Plot创建实例时，还默认xy平面上成图;为图形着色时，默认每一个栅元（cells）；颜色为随机分配。因此，如果您希望在xz平面上观察视图，并且着色时选择材料(material)，请更改Plot.basis 和 Plot.color_by 属性：<br>
> <strong>plot1.basis = 'xz' <br>
> plot1.color_by = 'material' <br> <br></strong>

如果您不喜欢分配的随机颜色，您还可以指明特定的栅元/材料应该是您选择的颜色：<br>
> <strong>plot1.colors = { water: 'blue', clad: 'black'} <br></strong>

<strong>或者这样表示 :</strong><br>
> <strong>plot1.colors = { water: (0, 0, 255),clad: (0, 0, 0) }<br><br></strong>

完成创建openmc.Plot实例后，需要将它们分配给openmc.Plots集合并将其导出到XML：<br>
> <strong>plots = openmc.Plots( [ plot1, plot2, plot3 ] )</strong>.....<strong> plots集合里有三个实例 </strong> <br>
<strong>plots.export_to_xml( )<br></strong>

<strong>或者这样表示 :</strong><br>
> <strong>plots = openmc.Plots( )<br>
plots.append(plot1)<br>
plots += [plot2, plot3]<br>
plots.export_to_xml( )<br><br></strong>


若您已经执行了openmc的输入卡文件（.py）,或已经拥有plot.xml文件，要生成图形，只需使用命令行标志（-p）运行openmc可执行文件 –plots.xml。完成后，您将拥有一个或多个 .ppm文件。<br><br>
> <strong>在该文件夹下打开终端： openmc   -p </strong><br><br>

在某些Linux发行版中，这些.ppm文件可以在本机中查看。如果您发现无法在系统上打开它们（windows默认打不开），您可能需要考虑将它们转换为其他格式（.png）。convert命令在大多数Linux发行版中可用的,它是ImageMagick包的一部分，可以轻松完成此操作 。（如果convert 命令使用不了，您需安装这个程序：sudo  apt  install  imagemagick ）<br>
> <strong>在该文件夹下打开终端： convert  plot_1.ppm  plot1.png <br></strong>

## 三维视图

该openmc.Plot 也可用来生成3D视图。只需简单地将Plot.type属性更改为“vowel”(立体图形)即可。在这种情况下，Plot.width和Plot.pixels属性应该是三个值 ：<br>
> <strong>vox_plot = openmc.Plot( ) <br>
vox_plot.type = 'voxel'<br>
vox_plot.width = (100., 100., 50.)<br>
vox_plot.pixels = (400, 400, 200)<br><br></strong>

立体图形的数据被写入HDF5文件。随后可以将.h5文件转换为标准网格格式，可以在ParaView，VisIt等中查看 。使用 openmc-voxel-to-silovtk命令可以将HDF5文件转换为VTK或SILO格式（注意：需要安装VTK或者silomesh）。一旦处理成标准3D文件格式，就可以使用ParaView或者Visit打开查看。关于ParaView、VisIt程序的使用，这里就不做操作指导了，请自行谷歌。<br>
> <strong>安装VTK:  conda  install  vtk  <br>
安装ParaView:  sudo  apt-get  install  paraview  <br></strong>

<strong>注意 : </strong>如果您定义的像素太高，程序（Visit，ParaView）运行图形文件将变得过于吃力。因此，如果您想要一个能够平滑渲染的精确图像，建议Z轴方向上的像素低一点。 </br>
