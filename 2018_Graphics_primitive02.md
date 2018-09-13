``` python

# opengl을 사용할 수 있도록 필요한 모듈을 import 한다.

from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

def myDisplay() :
    glClear(GL_COLOR_BUFFER_BIT)

    glBegin(GL_TRIANGLES)
    glVertex2f(0, 0)
    glVertex2f(1, 0)
    glVertex2f(1, 1)
    glEnd()

    glFlush()
    return

def main() :
    # glut 초기화
    glutInit(sys.argv)

    # glut를 이용한 윈도우 설정
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB)
    glutInitWindowSize(512,512)

    glutInitWindowPosition(100,100)
    glutCreateWindow(b"My First GL Window")

    glClearColor(1.0, 0.0, 0.0, 1.0) # rgba

    # display callback 등록
    glutDisplayFunc(myDisplay)

    # Enter main loop
    glutMainLoop()


if __name__ == "__main__" :
    main()


```