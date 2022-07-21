# Mobile Applications
## Robert LiKamWa, Yunxin Liu, Nicholas D. Lane, Lin Zhong. MoodScope: Building a Mood Sensor from Smartphone Usage Patterns. Proc. of ACM MobiSys, 2013.
文章设计了一款Moodscope手机应用，提取了12个特征，包括用户使用应用程序的类别、使用某类应用程序时长、时间序列特征（ two most recent pleasure-activeness pairs of previous mood averages）。以日常情绪平均值为标签，使用记录为特征表，对每个数据应用回归算法情绪维度来选择模型。Sequential Forward Selection选择特征。