Welcome to the link1 wiki!
package com.huawei.m2m.cig.tup.LinkList;

import java.util.Collections;
import java.util.Comparator;
import java.util.LinkedList;

public class LinkedSort {

    // 方法1，实现从小到大排序(默认也是从小到大排序)
    public static void f1() {
        LinkedList<String> linkedList = new LinkedList<>();
        linkedList.add(".php");
        linkedList.add(".html");
        linkedList.add(".java");

        System.out.println("sort linked way 1: 内排序 + String类");
        Collections.sort(linkedList);
        for (String str : linkedList) {
            System.out.println(str);
        }
    }

    // 方法2：实现从大到小排序
    public static void f2() {
        LinkedList<String> linkedList = new LinkedList<>();
        linkedList.add(".php");
        linkedList.add(".html");
        linkedList.add(".java");

        Comparator comparator2 = new Comparator<String>() {
            @Override
            public int compare(String o1, String o2) {
                if (o1.compareTo(o2) < 0) {
                    return 1;
                } else {
                    return -1;
                }
            }
        };

        System.out.println("sort linked way 2: 外排序 + String类");
        Collections.sort(linkedList, comparator2);
        for (String str : linkedList) {
            System.out.println(str);
        }
    }


    // 方法3：实现从大到小排序
    public static void f3() {
        LinkedList<String> linkedList = new LinkedList<>();
        linkedList.add(".php");
        linkedList.add(".html");
        linkedList.add(".java");

        Comparator comparator3 = new Comparator<String>() {
            @Override
            public int compare(String o1, String o2) {
                if (o1.compareTo(o2) < 0) {
                    return 1;
                } else {
                    return -1;
                }
            }
        };

        System.out.println("sort linked way 3: 外排序 + String类");
        linkedList.sort(comparator3);
        for (String str : linkedList) {
            System.out.println(str);
        }
    }

    //方法4：实现从大到小排序
    public static void f4() {
        LinkedList<Score> linkedList = new LinkedList<>();
        Score s1 = new Score(100, 50);
        Score s2 = new Score(100, 40);
        Score s3 = new Score(110, 20);
        linkedList.add(s1);
        linkedList.add(s2);
        linkedList.add(s3);


        System.out.println("sort linked way 4: 内排序 + 自定义类");
        Collections.sort(linkedList);
        for (Score s : linkedList) {
            System.out.println(s.sum + ":" + s.math);
        }
    }

    public static void f5() {
        System.out.println("sort linked way 5: 外排序 + 自定义类");
    }


    public static class Score implements Comparable<Score> {
        public int sum;
        public int math;

        public Score(int sum, int math) {
            this.sum = sum;
            this.math = math;
        }

        @Override
        public int compareTo(Score o) {
            return (this.sum != o.sum) ? (o.sum - this.sum) : (o.math - this.math);
        }
    }

    public static void main(String[] args) {

        f1();
        f2();
        f3();
        f4();
        f5();


    }
}
