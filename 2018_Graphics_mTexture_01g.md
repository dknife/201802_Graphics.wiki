``` python

from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

import numpy as np
from PIL import Image

tex = None
time = 0.0

def loadImage(imageName) :
    img = Image.open(imageName)
    img_data = np.array(list(img.getdata()), np.uint8)
    return img.size[0], img.size[1], img_data

def setTexture(fileName, option):
    imgW, imgH, myImage = loadImage(fileName)
    print(imgW, imgH, myImage)

    # texture image 생성
    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB,
                 imgW, imgH, 0, option,
                 GL_UNSIGNED_BYTE, myImage)

    # texture 매핑 옵션 설정
    glTexParameterf(GL_TEXTURE_2D,
                    GL_TEXTURE_WRAP_S, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D,
                    GL_TEXTURE_WRAP_T, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D,
                    GL_TEXTURE_MAG_FILTER, GL_LINEAR)
    glTexParameterf(GL_TEXTURE_2D,
                    GL_TEXTURE_MIN_FILTER, GL_NEAREST)



def drawQuad(x,y,z) :
    glPushMatrix()
    glTranslatef(x,y,z)
    glBegin(GL_QUADS)
    glMultiTexCoord2f(GL_TEXTURE0, 0,0)
    glMultiTexCoord2f(GL_TEXTURE1, 0,0)
    glMultiTexCoord2f(GL_TEXTURE2, 0, 0)
    glVertex3fv([-1, 1, 0])
    glMultiTexCoord2f(GL_TEXTURE0, 0, 1)
    glMultiTexCoord2f(GL_TEXTURE1, 0, 12)
    glMultiTexCoord2f(GL_TEXTURE2, 0, 1)
    glVertex3fv([-1,-1, 0])
    glMultiTexCoord2f(GL_TEXTURE0, 1, 1)
    glMultiTexCoord2f(GL_TEXTURE1, 12, 12)
    glMultiTexCoord2f(GL_TEXTURE2, 1, 1)
    glVertex3fv([ 1,-1, 0])
    glMultiTexCoord2f(GL_TEXTURE0, 1, 0)
    glMultiTexCoord2f(GL_TEXTURE1, 12, 0)
    glMultiTexCoord2f(GL_TEXTURE2, 1, 0)
    glVertex3fv([ 1, 1, 0])
    glEnd()
    glPopMatrix()

def myReshape(w, h) :
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    aspRatio = w / h
    gluPerspective(60, aspRatio, 0.1, 10)
    glViewport(0, 0, w, h)



def myDisplay():
    global tex, time

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,0,3, 0,0,0, 0,1,0)

    time += 0.01
    glRotatef(time, 1,1,1)
    glutSolidTeapot(1.0)
    glFlush()

    return

def GLInit() :
    global tex

    tex = glGenTextures(3)
    # tex[0], tex[1]

    # clear color setting
    glClearColor(0, 0, 0, 1)
    glEnable(GL_DEPTH_TEST)
    glEnable(GL_LIGHTING)
    glEnable(GL_LIGHT0)

    glActiveTexture(GL_TEXTURE0)
    glEnable(GL_TEXTURE_2D)
    glActiveTexture(GL_TEXTURE1)
    glEnable(GL_TEXTURE_2D)
    glActiveTexture(GL_TEXTURE2)
    glEnable(GL_TEXTURE_2D)

    glActiveTexture(GL_TEXTURE0)
    glBindTexture(GL_TEXTURE_2D,tex[0])
    setTexture("texture.jpg", GL_RGB)

    glActiveTexture(GL_TEXTURE1)
    glBindTexture(GL_TEXTURE_2D,tex[1])
    setTexture("texture.jpg", GL_RGB)
    # 자동 텍스처 좌표 생성 설정
    glEnable(GL_TEXTURE_GEN_S)
    glEnable(GL_TEXTURE_GEN_T)
    glTexGenf(GL_S, GL_TEXTURE_GEN_MODE, GL_SPHERE_MAP)
    glTexGenf(GL_T, GL_TEXTURE_GEN_MODE, GL_SPHERE_MAP)

    glActiveTexture(GL_TEXTURE2)
    glBindTexture(GL_TEXTURE_2D, tex[2])
    setTexture("spheremap-plaza.jpg", GL_RGB)
    # 자동 텍스처 좌표 생성 설정
    glEnable(GL_TEXTURE_GEN_S)
    glEnable(GL_TEXTURE_GEN_T)
    glTexGenf(GL_S, GL_TEXTURE_GEN_MODE, GL_SPHERE_MAP)
    glTexGenf(GL_T, GL_TEXTURE_GEN_MODE, GL_SPHERE_MAP)
    glMatrixMode(GL_TEXTURE)
    glLoadIdentity()
    glScalef(1,-1,1)
    glMatrixMode(GL_MODELVIEW)

    ### INVALID OPERATION 오류를 막기 위한
    ### 무의미한 호출
    glMultiTexCoord2f(0,0,0)

def main(arg) :
    # opengl glut initialization
    glutInit(arg)

    # window setting
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB | GLUT_DEPTH)
    glutInitWindowSize(600,600)
    glutInitWindowPosition(100, 100)
    glutCreateWindow(b"Texture")

    GLInit()

    glutReshapeFunc(myReshape)
    glutDisplayFunc(myDisplay)
    glutIdleFunc(myDisplay)

    glutMainLoop()


if __name__ == "__main__" :
    main(sys.argv)

```