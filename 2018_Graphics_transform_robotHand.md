``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

from math import *
angle = 0

def myReshape(w, h) :
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    aspRatio = w / h
    gluPerspective(60, aspRatio, 0.1, 100)
    glViewport(0,0,w,h)

def drawAxes() :
    glLineWidth(5)
    glBegin(GL_LINES)
    glColor3f(1,0,0)
    glVertex3f(0,0,0)
    glVertex3f(1,0,0)
    glColor3f(0, 1, 0)
    glVertex3f(0,0,0)
    glVertex3f(0,1,0)
    glColor3f(0, 0, 1)
    glVertex3f(0,0,0)
    glVertex3f(0,0,1)
    glEnd()
    glLineWidth(1)

def myDisplay():
    global angle


    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,4,15, 0,4,0, 0,1,0)

    glRotatef(angle, 0,1,0)
    angle += 0.01

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

    d = 0.75


    drawAxes()



    glTranslatef(0,2,0)
    drawAxes()
    glColor3f(1, 1, 0)
    glPushMatrix()
    glScalef(1, 4, 1)
    glutWireCube(1.0)
    glPopMatrix()

    glTranslatef(0, 2, 0)
    glRotatef(45, 1,0,0)
    glTranslatef(0, 3, 0)
    drawAxes()
    glColor3f(0,1,1)
    glPushMatrix()
    glScalef(0.3, 6, 0.3)
    glutWireCube(1.0)
    glPopMatrix()

    glPushMatrix() #############
    ### 손 A
    glTranslatef(0, 3, 0)
    glRotatef(45, 1, 0, 0)
    glTranslatef(0, 1, 0)
    drawAxes()
    glColor3f(0, 1, 1)
    glPushMatrix()
    glScalef(2, 2, 0.2)
    glutWireCube(1.0)
    glPopMatrix()
    glPopMatrix() ############

    ### 손 B
    glTranslatef(0, 3, 0)
    glRotatef(-45, 1, 0, 0)
    glTranslatef(0, 1, 0)
    drawAxes()
    glColor3f(0, 1, 1)
    glPushMatrix()
    glScalef(2, 2, 0.2)
    glutWireCube(1.0)
    glPopMatrix()

    glFlush()

    return

def main(arg) :
    # opengl glut initialization
    glutInit(arg)

    # window setting
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB | GLUT_DEPTH)
    glutInitWindowSize(1024,512)
    glutInitWindowPosition(100, 100)
    glutCreateWindow(b"First GL")

    # clear color setting
    glClearColor(0, 0, 0, 1)
    glEnable(GL_DEPTH_TEST)

    glutReshapeFunc(myReshape)
    glutDisplayFunc(myDisplay)
    glutIdleFunc(myDisplay)

    glutMainLoop()


if __name__ == "__main__" :
    main(sys.argv)
```