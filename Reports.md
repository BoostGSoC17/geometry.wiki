# Table of Contents
* [Pre Bonding](#pre-bonding)
    * [Change to Boost](#change-to-boost)
    * [Programming competency test](#Programming-competency-test)
    * [Study git branching model & commands](#study-git-branching-model-&-commands)
* [Bonding](#bonding)
    * [Previous Work](#previous-work)
    * [Learn C++ meta programming](#learn-C++-meta-programming)
* [Week 1](#week-1)
    * [Discuss and Refine the Project Goal 1](#discuss-and-refine-the-project-goal-1)
    * [Improve Proposal with Vissarion's comment 1](#improve-proposal-with-vissarions-comment-1)
    * [Getting start with Boost](#getting-start-with-boost)
    * [Test spherical comparable distance](test-spherical-comparable-distance)
* [Week 2](#week-2)
    * [Discuss and Refine the Project Goal 2](#discuss-and-refine-the-project-goal-2)
    * [Debug buffer](#debug-buffer)
    * [Implement the test tasks](#implement-the-test-tasks)
* [Week 3](#week-3)
    * [Improve Proposal with Vissarion's comment 2](#improve-proposal-with-vissarions-comment-2)
    * [Implement the test_geographic file](#implement-the-test_geographic-file)
* [Week 4](#week-4)
    * [Implement a function compare_length_of_two_segments](#implement-a-function-compare_length_of_two_segments)
* [Week 5](#week-5)
    * [Improve a function compare_length_of_two_segments](#improve-a-function-compare_length_of_two_segments)
    * [Implement compare_distance headers](#implement-compare_distance-headers)
* [Week 6](#week-6)
    * [Improve Proposal with Vissarion's comment 3](#improve-proposal-with-vissarions-comment-3)
    * [Learn and optimize Andoyer distance 1](#learn-and-optimize-andoyer-distance-1)
* [Week 7](#week-7)
    * [Test Approximations](#test-approximations)
    * [Issues from learing or contribution 1](#issues-from-learing-or-contribution-1)
* [Week 8](#week-8)
* [Week 9](#week-9)
    * [Comment](#comment)
    * [Improve flat_approximation](#improve-flat_approximation)
    * [Learn and optimize Andoyer distance 2](#learn-and-optimize-andoyer-distance-2)
* [Week 10](#week-10)
    * [Implement area of a sector of the ellipse](#implement-area-of-a-sector-of-the-ellipse)
    * [Learn Unit Test and Documentation](#learn-unit-test-and-documentation)
    * [Issues from learing or contribution 2](#issues-from-learing-or-contribution-2)
* [Week 11](#week-11)
    * [Learn and implement Andoyer and Lambert](#learn-and-implement-andoyer-and-lambert)
    * [Test result of Andoyer and Lambert](#test-result-of-andoyer-and-lambert)
* [Week 12](#week-12)

## Pre Bonding
### Change to Boost
* [x] Join the Boost Developer's mailing list and find a mentor [list](http://www.boost.org/doc/libs/1_63_0/)
* [x] Read the [Boost Discussion Policy](http://www.boost.org/community/policy.html)
* [x] Write message to the mailing list
### Programming competency test
* [x] Understand traits
* [x] Understand Boost.Geometry 
* [x] Finish Programming competency test of project 1&3
* [x] Fix remarks
### Study git branching model & commands
Link to study
* [x] http://nvie.com/posts/a-successful-git-branching-model/
* [x] https://git-scm.com/doc

## Bonding
### Previous Work
* [x] Continue improve [Proposal](https://docs.google.com/document/d/1wj9xPSmdehh9MzE-3MGHMu7cwMhDPASUEvU9pJbrW7k/edit?usp=sharing).
* [x] Finish fix the test code review from Zheng Luo.
* [x] Learn C++ meta programming.
* [x] Learn Boost.Geometry functions with [documents](http://www.boost.org/doc/libs/1_64_0/libs/geometry/doc/html/index.html) 
* [x] Learn Boost.Geometry [Contribution Tutorial](https://github.com/boostorg/geometry/wiki/Contribution-Tutorial).

~~Learn knowledge of geodesic from differential geometry and map projection.~~
* [x] Make a wiki page (TODO lists and weekly reports).
### Learn C++ meta programming

## Week 1
### Discuss and Refine the Project Goal 1
* [x]  Write a simple program using Boost.Geometry to show the performance(maybe in running times and memory used)between the performance of spherical distance computation vs. the comparable distance.[test_spherical_comparable_distance.cpp](https://gist.github.com/Rylynnn/617954a50d6f15457acc031dfb4cc68a/revisions#diff-66c88763ae3e1f374cc6727a2ae921c4R15)
* [x] Improve the test tasks.
* [ ] Improve Proposal with Vissarion's comment.
### Improve Proposal with Vissarion's comment 1
* [ ] List some algorithms from Boost Geometry that need to compare distances.
* [x] A similar problem we could study is the compare azimuths. Given p1, p2, q1, q2 we want to compare azimuth(p1,p2) vs. azimuth (q1,q2). The result again will be {larger than, less than, equal}. This problem appear in relational operations in Boost Geometry.Find places in the library that need to compare two azimuths.
* [x] Read and learn a [Link](https://www.cs.cmu.edu/~quake/robust.html), which not directly related but a useful reference for filtering in computational geometry is the following.
### Getting start with Boost
* OS: Linux Unbuntu 16.04
* Boost: Boost 1.64.0
* Path: ~/GSoC17/boost_1_64_0

Compile code with the following command:
```
c++ -I ~/GSoC17/boost_1_64_0 example.cpp -o example
```
To test the result, type:
```
./example
```
### Test spherical comparable distance
The test code is [test_spherical_comparable_distance.cpp](https://gist.github.com/Rylynnn/617954a50d6f15457acc031dfb4cc68a/revisions#diff-66c88763ae3e1f374cc6727a2ae921c4R15)

The compiled command is:
```
c++ -I ~/GSoC17/boost_1_64_0 test_spherical_comparable_distance.cpp -o test_spherical_comparable_distance
```

The simple result is;
```
rylynnn@rylynnn:~/GSoC17$ ./out
distance:17ms
comparable_distance:1ms
```
## Week 2
### Discuss and Refine the Project Goal 2
* [x] Debug this [the buffer algorithm can be used to create a buffer of a linestring, a multi point, a multi polygon](http://www.boost.org/doc/libs/1_64_0/libs/geometry/doc/html/geometry/reference/algorithms/buffer/buffer_7_with_strategies.html#geometry.reference.algorithms.buffer.buffer_7_with_strategies.examples) with GDB
* [x] Learn to debug with GDB.
* [x] Feedback the result of debug.
* [x] Learn the implement of comparable_ditance with GDB.
### Debug buffer
Using GDB not to find a bug but to see the execution of the program and understand what functions are called.
The target code is [debug_buffer.cpp](https://gist.github.com/Rylynnn/2a3934998f703313eb8bbaa501d63828).
the command of debug:
```
g++ -I ~/GSoC17/boost_1_64_0 -g debug_buffer.cpp -o debug_buffer
gdb debug_buffer
(gdb)b 44
(gdb)s
(gdb)n
(gdb)l
(gdb)q
```
The result is [debug_buffer_result.txt](https://gist.github.com/Rylynnn/2dce2cc8dfeaf3cee48356f99ce4c9d5).
### Implement the test tasks
#### Test spherical comparable distance
The test code is [test_spherical_comparable_distance.cpp](https://gist.github.com/Rylynnn/617954a50d6f15457acc031dfb4cc68a/revisions#diff-66c88763ae3e1f374cc6727a2ae921c4R15)

The compiled command is:
```
c++ -I ~/GSoC17/boost_1_64_0 test_spherical_comparable_distance.cpp -o test_spherical_comparable_distance
```

The simple result is;
```
rylynnn@rylynnn:~/GSoC17$ ./out
distance:17ms
comparable_distance:1ms
```
#### Improve the test case
* Create test case with [test_task_cd.cpp](https://gist.github.com/Rylynnn/ac996c516a81453c8aefda0d4235ab89).
* Test the updated code [test_spherical_comparable_distance.cpp](https://gist.github.com/Rylynnn/dc0c7b175744d7d4807cc95848141389)
* Here is the input data[testcase_cd.out](https://gist.github.com/Rylynnn/2aec401077c2861cba5403d6fb537765) for test, and the output data [testresult_cd.out](https://gist.github.com/Rylynnn/0c1637bafd0d3eaf0e605300a2d1f545) for test.
* Change to divide by CLOCKS_PER_SEC to get seconds. if you do not divide with CLOCKS_PER_SEC you are actually counting cpu clocks i.e. no secs or msec.
* Add loops to make timing not looks small.
# Week 3
### Improve Proposal with Vissarion's comment 2
* [ ]  See for [example](https://github.com/boostorg/geometry/blob/develop/include/boost/geometry/strategies/geographic/intersection.hpp#L336) where we test if two points are on the same side of some geodesic segment. 
* [x] Learn [Spherical trigonometry](https://en.wikipedia.org/wiki/Spherical_trigonometry).
* [x] Learn [Geographic coordinate system](https://en.wikipedia.org/wiki/Geographic_coordinate_system)
* [x] Learn [Haversine formula](https://en.wikipedia.org/wiki/Haversine_formula).
### Implement the test_geographic file
PR: https://github.com/boostorg/geometry/pull/401
#### Implement test_geographic.cpp
* [x] Implement the test file to compare the distance of segment p1,p2 to segment
p3,p4. I test two cases one with distance and one with compare
distance. make the consistency print.
* [x] And note the change of how to correctly compute time!
* [x] Create a file to test your implementation using a file similar to
https://github.com/vissarion/geometry/blob/feature/comparable_distance_geo/example/test/comparable_distance.cpp
* [x] Be sure that the consistency test is true. Of course there could be cases where that test is not true but this will be the next task.
#### Implement comparable_geographic_distance.hpp
* [x] Implement comparable_geographic_distance.hpp
* [x] Create the branch and pull the work to github.
* [comparable_geographic_distance.hpp](https://github.com/BoostGSoC17/geometry/blob/feature/filter/include/boost/geometry/algorithms/comparable_geographic_distance.hpp) in geometry/include/boost/geometry/algorithms.
* [test_geographic.cpp](https://github.com/BoostGSoC17/geometry/blob/feature/filter/example/test_geographic.cpp) in geometry/example.
* test_geographic.cpp use vincenty strategy to calculate strategy. [comparable_distance](https://github.com/vissarion/geometry/blob/feature/comparable_distance_geo/example/test/comparable_distance.cpp) from Vissarion use [haversine](https://github.com/boostorg/geometry/blob/develop/include/boost/geometry/strategies/spherical/distance_haversine.hpp#L88) to avoid sqrt, asin etc. I implement comparable_geographic_distance.hpp, which is similiar to [comparable_distance_interface.hpp](https://github.com/BoostGSoC17/geometry/blob/feature/filter/include/boost/geometry/algorithms/detail/comparable_distance/interface.hpp)

# Week 4
### Implement a function compare_length_of_two_segments
#### Implementation
* [x] Implement a function compara_length_of two_segments(p1, p2, p3, p4).
* [x] Compute lehgth of p1, p2 and the length of p3, p4 using Euclidean distance and return the result of comparion.
* [x] Use 2D geographic points.
#### Report and expandation
* [x] Implement and test also two other methods instead of pythagoras.
* haversine 
* local earth approximation as a flat. should be implemented from [here](http://www.edwilliams.org/avform.htm#flat), and used in the special case when p1=p3 that is when the two segments have a common endpoint. 
* [x] Create several examples to test for this case and observe where inconsistencies appear.
* [x] Keep the cartesian version
* [x] Fix the problems with indentation in your file
* Fix the problem with add the following command in ~/.vimrc:
```
set expandtab
```
then command
```
:retab!
```
* [x] Use comments in code, keep them short but descriptive

# Week 5
### Improve a function compare_length_of_two_segments
* [x] Learn Geodesic calculations about reduced length, geodesic scale, area from [Link](https://geographiclib.sourceforge.io/html/classGeographicLib_1_1Geodesic.html)
> reduced length. If we fix the first point and increase azi1 by dazi1 (radians), the second point is displaced m12 dazi1 in the direction azi2 + 90°. The quantity m12 is called the "reduced length" and is symmetric under interchange of the two points. On a curved surface the reduced length obeys a symmetry relation, m12 + m21 = 0. On a flat surface, we have m12 = s12. The ratio s12/m12 gives the azimuthal scale for an azimuthal equidistant projection.
geodesic scale. Consider a reference geodesic and a second geodesic parallel to this one at point 1 and separated by a small distance dt. The separation of the two geodesics at point 2 is M12 dt where M12 is called the "geodesic scale". M21 is defined similarly (with the geodesics being parallel at point 2). On a flat surface, we have M12 = M21 = 1. The quantity 1/M12 gives the scale of the Cassini-Soldner projection.
area. The area between the geodesic from point 1 to point 2 and the equation is represented by S12; it is the area, measured counter-clockwise, of the geodesic quadrilateral with corners (lat1,lon1), (0,lon1), (0,lon2), and (lat2,lon2). It can be used to compute the area of any simple geodesic polygon.
### Implement compare_distance headers 
#### Learn Guidelines for Developers
Link: https://github.com/boostorg/geometry/wiki/Guidelines-for-Developers
Issue from learning:
* Do not know the meaning of
> References and pointers should be formatted emphasizing type, not syntax:
> ```
> T const& t;
> T* t;
> T* const t;
> T const* t;
> T const* const t;
> ```
#### Implement compare_distance headers
* [compare_length_andoyer.hpp](https://github.com/BoostGSoC17/geometry/blob/feature/filter/include/boost/geometry/formulas/compare_length_andoyer.hpp)
* [compare_length_haversine.hpp](https://github.com/BoostGSoC17/geometry/blob/feature/filter/include/boost/geometry/formulas/compare_length_haversine.hpp)
* [flat_approximation.hpp](https://github.com/BoostGSoC17/geometry/blob/feature/filter/include/boost/geometry/formulas/flat_approximation.hpp)
* [cartesine_distance.hpp](https://github.com/BoostGSoC17/geometry/blob/feature/filter/include/boost/geometry/formulas/cartesine_distance.hpp)
# Week 6
### Improve Proposal with Vissarion's comment 3
* [x] Learn Andoyer distance with [Geographic Distance and Azimuth Calculations](http://www.codeguru.com/cpp/cpp/algorithms/article.php/c5115/Geographic-Distance-and-Azimuth-Calculations.htm)
* We can not Calculate with The Area of a Sector of an Ellipse for:
> On the surface of a sphere, geodesics lie along great circles (i.e. a circle with its center at the center of the sphere). An ellipsoid geodesic is a minimum-distance path on an ellipsoid, and you might be tempted to think it's a great-ellipse (an ellipse where the center of the ellipse is located at the center of the Earth). If you think it's a great-ellipse, you are right in some cases; in other cases, it is not an ellipse but an ill-defined oval of some sort. 
### Learn and optimize Andoyer distance 1
#### Goal
* [x] Could we chop out some trigonometric or other functions to create a comparable andoyer?
#### Report
* _http://nacc.upc.es/tierra/node16.html_ I can not open this link.
* _http://sci.tech-archive.net/Archive/sci.geo.satellite-nav/2004-12/2724.html_ I can not understand the formulas, do they write in LeTaX?
* _http://home.att.net/~srschmitt/great_circle_route.html_ I can not open this link too.
* _http://www.codeguru.com/cpp/cpp/algorithms/article.php/c5115/Geographic-Distance-and-Azimuth-Calculations.htm_ I read this paper, but did not find the implement of andoyer distance, could you explain them for me? BTW I know the implement of ellipse model, could you please check the correctness?
* _https://futureboy.us/frinksamp/navigation.frink_ The first implementation of this page is vincenty, but the following function does not same as what andoyer_inverse.hpp wrote in Boost.Geometry, I did not figure out the formula of andoyer, so I tried to read these two codes to understand, but I failed, could you help me about this?
* _http://www.voidware.com/earthdist.html_ I can not open this link too.
* _http://www.dtic.mil/docs/citations/AD0627893_
* _http://www.dtic.mil/docs/citations/AD703541_
This two papers were so long, so I just browse them for a short time, do I need to learn them, or could you please
help me to learn andoyer from them?
# Week 7
### Test Approximations
#### Report
All the test files are [here](https://github.com/BoostGSoC17/geometry/tree/feature/filter/example/test_approximation/test_begin_equator)

For Haversin:
Before I  started the work of testing:
I studied Haversine formula, as we know that haversin(θ) = sin2(θ/2) is monotonicallly 
increaseing with θ in (0,π), then we can see the haversine formula:
![haversine](https://wikimedia.org/api/rest_v1/media/math/render/svg/47a496cca1b6d57e0ae7b462c1678660392d1057)
In spherical model, r is constant value, and we calculate the length of two points, value d / r 
will always in the range of (0,π), so we can simply approximately calculate length by haversine,
and we need to find the point when haversine calculation different from vincenty calculation.

I tried to create example, I fixed the first segment's starting point p1 on (0,0), and then make it's ending
point p2 active from p1's symmetrical location to approach p1, then for every p1, p2, I fixed the second 
segment's first point p3 on (0, 10), then putted p4 same operation with p2.

* the code of creating test haversine case is [tc_equator.cpp](https://github.com/BoostGSoC17/geometry/blob/feature/filter/example/test_approximation/test_begin_equator/tc_equator.cpp)
* the code of tesr haversine formula is [testcase_begin_equator.cpp](https://github.com/BoostGSoC17/geometry/blob/feature/filter/example/test_approximation/test_begin_equator/testcase_begin_equator.cpp), 
**I output the result if haversine calculation is different from vincenty calculation.** 
* the input file is [tc_begin_equator.in](https://github.com/BoostGSoC17/geometry/blob/feature/filter/example/test_approximation/test_begin_equator/tc_begin_equator.in), and the output file is [tc_begin_equator.out](https://github.com/BoostGSoC17/geometry/blob/feature/filter/example/test_approximation/test_begin_equator/tc_begin_equator.out)
* As we can see for segments close to equator with latitude less than 23 the haversine suffices for comparison, 

For flat_approximation:
I used the same method to create test cases, but the difference is I made p3 equal to p1.
* the code of creating test flat_approximiation case is [tc_equator_flat.cpp](https://github.com/BoostGSoC17/geometry/blob/feature/filter/example/test_approximation/test_begin_equator/tc_equator_flat.cpp)
* the code of tesr haversine formula is [testcase_begin_equator_flat.cpp](https://github.com/BoostGSoC17/geometry/blob/feature/filter/example/test_approximation/test_begin_equator/testcase_begin_equator_flat.cpp), 
**I output the result if haversine calculation is equal to vincenty calculation.** 
* the input file is [tc_begin_equator_flat.in](https://github.com/BoostGSoC17/geometry/blob/feature/filter/example/test_approximation/test_begin_equator/tc_begin_equator_flat.in), and the output file is [tc_begin_equator_flat.out](https://github.com/BoostGSoC17/geometry/blob/feature/filter/example/test_approximation/test_begin_equator/tc_begin_equator_flat.out)
* As we can see for segments close to equator use flat_approximiation have more complicated, may be it related to subtraction of the length of two segments, I need to make it clearer.
#### Question
* [ ] In http://www.edwilliams.org/avform.htm#flat there is a fixed point used. In your example that fixed point is (0,0) right? What happens if you use another fixed point e.g. (0,k) for k=0,1,...,90 ? 
### Issues from learing or contribution 1
##### Guidelines for Developers
* Do not know the meaning of
> References and pointers should be formatted emphasizing type, not syntax:
> ```
> T const& t;
> T* t;
> T* const t;
> T const* t;
> T const* const t;
> ```
# Week 8
This week I asked Vissarion for 10 days off because of my sickness, after that I came back and worked harder to finished the task.
# Week 9
### Comment
Remember that your final goal is to have a faster way to compare lengths of segments(mostly care about one common point ie. p1=p3). If you can have it for some specific inputs only, it's a partial solution which is not bad. Also if some solution e.g. haversine does not work for some inputs this sis also interesting should be noted down.
### Improve flat_approximation
* [x] There are repeated parts in my formula, to avoid this we have functions ;)
* [ ] The formula in http://www.edwilliams.org/avform.htm#flat is defined for two points p0=(lon0,lat0) (which is the fixed point) and p=(lon,lat). So then when you have the formula you should call it with p1,p2 first
and p1,p4 then compare.
* [x] Get your parameters like radius from the input spheroid and note handwritten 
       r.e. use get_radius<>(spheroid)on.hpp
### Learn and optimize Andoyer distance 2
#### Goal
* [x] Learn Andoyer distance with [Geographic Distance and Azimuth Calculations](http://www.codeguru.com/cpp/cpp/algorithms/article.php/c5115/Geographic-Distance-and-Azimuth-Calculations.htm)
* We can not Calculate with The Area of a Sector of an Ellipse for:
> On the surface of a sphere, geodesics lie along great circles (i.e. a circle with its center at the center of the sphere). An ellipsoid geodesic is a minimum-distance path on an ellipsoid, and you might be tempted to think it's a great-ellipse (an ellipse where the center of the ellipse is located at the center of the Earth). If you think it's a great-ellipse, you are right in some cases; in other cases, it is not an ellipse but an ill-defined oval of some sort. 
# Week 10
### Implement area of a sector of the ellipse
~~* [ ] Implement area of a sector of the ellipse with Proposal.~~

**Change the goal of project**
### Discuss and Refine the Project Goal 3
* [x] Implement the code

-- flat earth approximation

~~-- area of a sector of the ellipse~~

-- comparable andoyer

_****_**Add:**_****_
_****_**-- comparable lambert**_****_
### Learn Unit Test and Documentation
* [x] Learn Documentation from [Generating and Improving Documentation](https://github.com/boostorg/geometry/wiki/Generating-and-Improving-Documentation)
* [x] Learn to write Jamfile with [Writing Jamfiles](http://www.boost.org/doc/libs/1_33_1/doc/html/bbv2/advanced/jamfiles.html) and [Jamfile](http://www.boost.org/doc/libs/1_33_1/Jamfile)
* [x] Build documentation local and finish configure the environment by following docs [Generating and Improving Documentation](https://github.com/boostorg/geometry/wiki/Generating-and-Improving-Documentation)
* Put a bug of Documents: [Some problem in Generating and Improving Documentation #414](https://github.com/boostorg/geometry/issues/414)
### Issues from learing or contribution 2
##### Add issue on boost/geometry:
https://github.com/boostorg/geometry/issues/414

UPDATE: Successfully fixed

##### Fix error:
```
pyconfig.h no such file or directory boost
```
with:
```
sudo apt-get python-dev install
```

##### Add PATH in ~/.bashrc:
```
export http_proxy=http://localhost:8123
export INCLUDE=/home/rylynnn/boost:$INCLUDE
export LIBRARY_PATH=/home/rylynnn/boost/stage/lib:$LIBRARY_PATH
export BOOST_ROOT=/home/rylynnn/boost:$BOOST_ROOT

export PATH=/home/rylynnn/boost:/home/rylynnn/boost/dist/bin:/home/rylynnn/bin:/home/rylynnn/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:/home/rylynnn/.vimpkg/bin
```

#### Inverse problem
* [x] Learn the geodetic forward and inverse problems from [inverse problem](https://en.wikipedia.org/wiki/Inverse_problem)
# Week 11
### Learn and implement Andoyer and Lambert
#### Implement of Andoyer and Lambert:
* [compare_length_andoyer.hpp](https://github.com/BoostGSoC17/geometry/blob/feature/filter/include/boost/geometry/formulas/compare_length_andoyer.hpp)
* [compare_length_lambert.hpp](https://github.com/BoostGSoC17/geometry/blob/feature/filter/include/boost/geometry/formulas/compare_length_lambert.hpp)

#### Reference:
https://archive.fosdem.org/2017/schedule/event/geo_boost_geography/attachments/slides/1748/export/events/attachments/geo_boost_geography/slides/1748/FOSDEM17_vissarion.pdf

Andoyer:
http://www.codeguru.com/cpp/cpp/algorithms/article.php/c5115/Geographic-Distance-and-Azimuth-Calculations.htm
http://jmst.ntou.edu.tw/marine/21-3/287-299.pdf

Lambert:
http://www.ilouzhu.com/yuedu/9vnt.html
http://jmst.ntou.edu.tw/marine/21-3/287-299.pdf

### Test result of Andoyer and Lambert
#### Test Andoyer
https://github.com/BoostGSoC17/geometry/tree/feature/filter/example/test_approximation/test_andoyer
* The code of test andoyer:[test_andoyer.cpp](https://github.com/BoostGSoC17/geometry/blob/feature/filter/example/test_approximation/test_andoyer/test_andoyer.cpp)
* I random almost 10000 test case to test the code, and the result is:
```
The number of testcase:98367
The number of different result:24366
```
#### Test Andoyer
https://github.com/BoostGSoC17/geometry/tree/feature/filter/example/test_approximation/test_lambert
* The code of test lambert:[test_lambert.cpp](https://github.com/BoostGSoC17/geometry/blob/feature/filter/example/test_approximation/test_lambert/test_lambert.cpp)
* I random almost 10000 test case to test the code, and the result is:
```
The number of testcase:98367
The number of different result:24406
```
**To make the test more convenient, I implement a header of comparable vincenty: [compare_length_vincenty.hpp](https://github.com/BoostGSoC17/geometry/blob/feature/filter/include/boost/geometry/formulas/compare_length_vincenty.hpp)**
# Week 12
